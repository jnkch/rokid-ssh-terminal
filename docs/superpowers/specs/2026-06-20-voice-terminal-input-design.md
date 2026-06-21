# Voice Terminal Input — Design Spec

**Date:** 2026-06-20  
**Status:** Approved for implementation  
**Feature:** Push-to-talk voice input injected into terminal PTY

---

## Problem

The Rokid glasses touchpad has no physical keyboard. Entering text (commands, passwords, long paths) requires connecting a Bluetooth keyboard. Voice input would make the glasses-only terminal genuinely usable without peripherals.

---

## Decision Record

| Decision | Choice | Why |
|---|---|---|
| Push-to-talk trigger | `KEY_PROG1` hold | Already available on touchpad; single dedicated button |
| Injection mode | Utterance-boundary | Full utterance arrives as `completed` — enables command detection before injection |
| Live feedback | Overlay status bar | Shows partial transcript during recording so user knows audio is being captured |
| STT engine | OpenAI `gpt-4o-mini-transcribe` | Best accuracy on technical/CLI vocabulary; project already has BRIEFING doc with full integration pattern |
| Audio source | `MediaRecorder.AudioSource.MIC` | App runs *on* glasses — mic is local, no BT SCO needed (that's a phone-app concern) |
| Text injection point | `TerminalController.sendText()` | New method on existing interface; routes to the same shell OutputStream as keyboard input |

---

## Architecture

```
KEY_PROG1 KeyDown (TerminalActivity.onPreviewKeyEvent)
  → VoiceInputController.startListening()
      → AudioRecord opens (24kHz mono PCM from glasses mic array)
      → OkHttp WebSocket connects → OpenAI Realtime Transcription API
      → session.update sent (server_vad, silence_duration_ms=500)
      → streaming loop: read 100ms PCM chunks → base64 → input_audio_buffer.append

      ← delta event  → partialTranscript StateFlow update
                        TerminalActivity voice bar shows live text

      ← completed event → VoiceCommandParser.parse(utterance)
                           ┌── command detected ──▶ controller.sendText(escapeSequence)
                           └── plain text ──────▶ controller.sendText(transcript)

KEY_PROG1 KeyUp
  → VoiceInputController.stopListening()
      → stop AudioRecord
      → close WebSocket
      → partialTranscript = null (hide overlay)
```

---

## Files

### New files

#### `glasses-app/src/main/java/com/clawsses/glasses/voice/VoiceInputController.kt`

Responsibilities:
- Own the `AudioRecord` and OkHttp `WebSocket` lifecycle
- Expose `isListening: StateFlow<Boolean>` and `partialTranscript: StateFlow<String?>` (null = not recording)
- Accept a callback `onUtterance: (String) -> Unit` for completed transcripts
- `startListening()` — open AudioRecord, connect WebSocket, send session config, start streaming coroutine
- `stopListening()` — stop streaming, close AudioRecord, close WebSocket
- `destroy()` — `stopListening()` + cancel coroutine scope

Key implementation notes:
- WebSocket is opened fresh on each `startListening()` call (not persisted across presses)
- `partialTranscript` accumulates deltas across one WebSocket session; reset on `stopListening()`
- AudioRecord buffer: `AudioRecord.getMinBufferSize(24000, CHANNEL_IN_MONO, ENCODING_PCM_16BIT)`
- Read loop target: 100ms chunks (`2400 samples × 2 bytes = 4800 bytes`)
- PCM bytes → `Base64.encodeToString(bytes, Base64.NO_WRAP)` → `input_audio_buffer.append` JSON

WebSocket events to handle:

| Event type | Action |
|---|---|
| `conversation.item.input_audio_transcription.delta` | Append `delta.delta` to partial transcript accumulator; update StateFlow |
| `conversation.item.input_audio_transcription.completed` | Call `onUtterance(transcript)` |
| `input_audio_buffer.speech_started` | (optional) visual indicator pulse |
| `error` | Log; update partialTranscript to show error message briefly |

OpenAI session config (sent immediately after WebSocket opens):
```json
{
    "type": "session.update",
    "session": {
        "type": "transcription",
        "audio": {
            "input": {
                "format": { "type": "audio/pcm", "rate": 24000 },
                "noise_reduction": { "type": "near_field" },
                "transcription": {
                    "model": "gpt-4o-mini-transcribe",
                    "language": "en"
                },
                "turn_detection": {
                    "type": "server_vad",
                    "threshold": 0.5,
                    "prefix_padding_ms": 300,
                    "silence_duration_ms": 500
                }
            }
        }
    }
}
```

#### `glasses-app/src/main/java/com/clawsses/glasses/voice/VoiceCommandParser.kt`

Single function: `fun parse(utterance: String): ParseResult`

```kotlin
sealed class ParseResult {
    data class Text(val text: String) : ParseResult()
    data class Command(val bytes: ByteArray) : ParseResult()
    object Discard : ParseResult()
}
```

Command map (case-insensitive, regex):

| Spoken phrase(s) | Terminal bytes | Notes |
|---|---|---|
| "press enter", "enter that", "send that" | `\r` | Carriage return |
| "escape", "press escape", "hit escape" | `` | ESC |
| "control c", "cancel that", "interrupt" | `` | ETX (SIGINT) |
| "control d", "end of file", "logout" | `` | EOT (EOF/logout) |
| "control z", "suspend that" | `` | SUB (SIGTSTP) |
| "tab", "press tab", "autocomplete" | `\t` | TAB completion |
| "backspace", "delete that" | `` | DEL |
| "clear screen", "clear terminal" | `clear\r` | Shell clear command |
| "up arrow", "previous command" | `[A` | ANSI cursor up |
| "down arrow", "next command" | `[B` | ANSI cursor down |

For non-command utterances: return `Text(utterance)` with filler word removal ("um", "uh", "like", "you know"). Strip leading/trailing whitespace.

Return `Discard` for utterances that are empty after stripping.

---

### Modified files

#### `glasses-app/src/main/java/com/clawsses/glasses/terminal/TerminalController.kt`

Add one method to the interface:

```kotlin
fun sendText(text: String)
```

#### `glasses-app/src/main/java/com/clawsses/glasses/terminal/InteractiveTerminalController.kt`

Implement `sendText`:

```kotlin
override fun sendText(text: String) {
    scope.launch { writeToShell(text.toByteArray(Charsets.UTF_8)) }
}
```

(`writeToShell` already exists at line 194 and handles `writeLock`.)

#### `glasses-app/src/main/java/com/clawsses/glasses/local/LocalTerminalController.kt`

Implement `sendText`:

```kotlin
override fun sendText(text: String) {
    writeToShell(text.toByteArray(Charsets.UTF_8))
}
```

(`writeToShell` already exists at line 118.)

#### `glasses-app/src/main/java/com/clawsses/glasses/TerminalActivity.kt`

Changes:
1. Create `VoiceInputController` instance (lifecycle-tied to the Activity, not Compose)
2. Add `voiceState: StateFlow<String?>` to thread through to the UI
3. In `onPreviewKeyEvent`: handle `KEY_PROG1` KeyDown and KeyUp — **important**: the current lambda short-circuits with `return@onPreviewKeyEvent false` if `!event.isCtrlPressed`. Restructure to check KEY_PROG1 first (before the Ctrl guard), then fall through to Ctrl+=/Ctrl+- handling
4. Add voice overlay bar to `TerminalScreen` Column (between Terminal Surface and error Text)
5. Call `voiceController.destroy()` in `onDestroy()`

KEY_PROG1 key constant: `Key(android.view.KeyEvent.KEYCODE_PROG1)` (Compose `Key` from integer keycode)

Voice overlay: a `Text` composable that appears when `partialTranscript != null`:
- Solid dark green background (`Color(0xFF003300)`) at the bottom of the screen
- Shows `"● " + (partialTranscript.ifEmpty { "Listening..." })` in `Color(0xFF00FF00)`
- Monospace, 10sp, `modifier = Modifier.fillMaxWidth().padding(4.dp)`

#### `glasses-app/build.gradle.kts`

Add OkHttp to dependencies:

```kotlin
implementation("com.squareup.okhttp3:okhttp:4.12.0")
```

Also add `BuildConfig` field for the API key (already has `buildFeatures { buildConfig = true }`):

```kotlin
buildConfigField("String", "OPENAI_API_KEY",
    "\"${localProperties.getProperty("openai.apiKey", "")}\"")
```

#### `glasses-app/src/main/AndroidManifest.xml`

Add permission (`INTERNET` is already present):

```xml
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

`RECORD_AUDIO` is a dangerous permission requiring runtime grant. Request it in `TerminalActivity.onCreate()` before starting voice.

#### `local.properties`

Add (not committed to git):

```properties
openai.apiKey=sk-...
```

---

## Permissions Flow

`RECORD_AUDIO` is a dangerous permission. Add runtime permission request in `TerminalActivity`:

- On first KEY_PROG1 press: check `ContextCompat.checkSelfPermission(RECORD_AUDIO)`
- If not granted: call `ActivityCompat.requestPermissions(...)` — this shows the system dialog
- On grant: proceed with `voiceController.startListening()`
- On deny: show a brief `Text` in the overlay "Microphone permission denied"
- After grant, the permission persists across app restarts (user only sees dialog once)

---

## Error Cases

| Condition | Behavior |
|---|---|
| No internet | WebSocket fails to connect; overlay shows "No connection" for 2s then hides |
| OpenAI API error (e.g., invalid key) | Log error; overlay shows error message briefly |
| Microphone busy (another app) | `AudioRecord.startRecording()` fails; overlay shows "Mic unavailable" |
| `KEY_PROG1` released before WebSocket connects | `stopListening()` called; WebSocket open cancelled |
| Utterance is entirely a command | Command injected; no text typed |

---

## What This Does NOT Do

- No local fallback STT (offline use without voice is the same as today)
- No language detection or language switching (English hardcoded)
- No persistent WebSocket (each KEY_PROG1 hold opens a fresh connection)
- No voice in `ControlSurfaceActivity` (only in `TerminalActivity`)
- Does not handle the iMessage integration request (separate feature)

---

## Build Sequence

Implement in this order to avoid compiler errors at each step:

1. `TerminalController.kt` — add `sendText` to interface
2. `InteractiveTerminalController.kt` — implement `sendText`
3. `LocalTerminalController.kt` — implement `sendText`
4. `VoiceCommandParser.kt` — no external deps, pure logic, easy to unit test
5. `VoiceInputController.kt` — depends on OkHttp + AudioRecord
6. `build.gradle.kts` — add OkHttp, BuildConfig field (sync Gradle before step 5)
7. `AndroidManifest.xml` — permissions
8. `TerminalActivity.kt` — wire everything together, add UI
9. `local.properties` — add API key
10. Build + deploy to glasses via ADB

---

## Open Questions for Implementation

None — all design decisions are settled. The above is the complete spec.
