# Recorder

A small, native macOS **menu-bar app** that records your meetings and voice notes with one
click. It captures **two audio sources at once** and mixes them into a single stereo file —
so you can always tell who was on the call from who was in the room:

- **Desktop / system audio → Left channel** (the people you hear through your speakers)
- **Your microphone → Right channel** (you, and anyone physically with you)

Optionally, it then hands the recording to a **local pipeline** that transcribes it with Whisper,
writes the summary and publishes the notes to Obsidian or Notion.

Based on [tobi/recorder](https://github.com/tobi/recorder) by Tobi Lütke, which records the two
channels and transcribes with Gemini. This version adds the local pipeline, automatic Teams
recording, a processing queue and a native macOS interface.

Pure Swift / SwiftUI. No Dock icon, no external runtime dependencies, no ffmpeg — just a
single ad-hoc-signed `.app`.

---

## Why two channels?

Most recorders give you one muddy mono mix. By hard-panning **system audio left** and **your
mic right**, the channels stay cleanly separated:

- You can mute/solo either side in any audio editor.
- Diarization gets a massive head start — "left channel" is almost always the remote
  participants and "right channel" is almost always you.
- It survives crashes: each source is written to its **own raw file continuously**, and the
  stereo mix is produced only when you hit Save. A crash loses at most a fraction of a second.

---

## Features

- **One-click Record / Pause / Save / Trash** from a compact menu-bar panel.
- **Live level meters** for both channels (desktop L, mic R).
- **Calendar-aware**: the panel lists nearby meetings (last couple, the current one, and the
  next couple). Click one to start a recording named after it; the in-progress meeting is
  highlighted.
- **Local processing** when a recording is saved (toggleable): transcription, summary and notes
  published to Obsidian or Notion, with a queue and retry.
- **Recordings library**: browse and re-open past recordings and their transcripts right from
  the panel, even after a relaunch.
- **Silence auto-stop**: ends a recording after a configurable period of two-channel silence
  (default 5 min), so a forgotten recording doesn't run forever.
- **Meeting-end notification** with a "Stop Recording" action when a meeting's scheduled end
  passes while you're still recording.
- **Automatic Teams capture**: starts at app launch and listens to Core Audio for Teams
  opening the microphone, so scheduled meetings and ad-hoc calls are both caught without
  opening the panel. Recording starts a few seconds after Teams takes the mic and stops once
  Teams releases it. No polling and no extra permission; toggleable under Preferences > Teams.
- **System-audio watchdog** that rebuilds the Core Audio tap if macOS's known process-tap
  regression makes it go silent mid-recording.

---

## How it works (architecture)

The design is documented in depth in [`docs/research-notes.md`](docs/research-notes.md). The
short version:

| Concern | Approach |
| --- | --- |
| **Desktop audio** | Core Audio **process tap** (`CATapDescription` + `AudioHardwareCreateProcessTap`) wrapped in a tap-only private aggregate device, driven by an IOProc. Needs only the *Audio Recording* permission — **not** Screen Recording. |
| **Microphone** | A separate `AVAudioEngine` input tap. Format is read from the device (never hardcoded — Bluetooth mics report odd sample rates). |
| **Two captures, merged on stop** | Each source streams to its own raw `.caf`. They're aligned (via first-buffer host-time skew), resampled to a common 48 kHz, interleaved (L=desktop, R=mic), and encoded to AAC `.m4a` only on Save. The raw files are kept. |
| **Realtime safety** | The IOProc runs on a hard-realtime thread (~10 ms deadline). It does **memcpy only**, into a lock-free single-producer/single-consumer [ring buffer](Sources/Recorder/FloatRingBuffer.swift); a background thread drains the ring to disk. No `malloc`, no file I/O on the audio thread — which is what eliminates the buffer-boundary clicks a naive `write()`-in-the-callback design produces. |
| **Processing** | Runs the local `transcribe` repository with Docker Compose, one recording at a time, and reads back the published link. |

---

## Requirements

- **macOS 15+** (the realtime ring buffer uses the `Synchronization` module's `Atomic`).
- **Xcode 26 / Swift 6.x** to build. Developed and tested on macOS 26.3, Apple Silicon.
- **Docker Desktop** and a `transcribe` pipeline folder if you want processing (optional; recording works without it).

---

## Build & run

```sh
./build.sh           # swift build -c release, then assemble + ad-hoc-sign Recorder.app
open ./Recorder.app  # launches as a menu-bar item (no Dock icon)
```

You can also open `Package.swift` in Xcode and run from there.

The app is **non-sandboxed** and **ad-hoc signed**. If you rebuild with a different signature,
macOS may re-issue the permission prompts (TCC tracks the code signature).

---

## Permissions

Granted on first use via standard system prompts (declared in `Info.plist`):

- **Microphone** — to capture your voice.
- **System Audio Recording** — desktop audio via the Core Audio process tap. This is the
  *audio* permission, **not** Screen Recording; you'll see the purple privacy dot while
  recording.
- **Calendars (full access)** — to list nearby meetings and name recordings after them.
- **Notifications** — for the "meeting ended — still recording" alert.

---

## Processing setup

1. Open **Ajustes** and select your local `transcribe` repository (the folder containing
   `docker-compose.yml`). Docker Desktop must be running to process recordings.
2. Choose the recording context in the panel. Contexts come from your configured media folders.
3. Save a recording and select **Processar**, or enable automatic processing in settings.

Recording and processing have independent lifecycles. You can record, pause, save or discard
another capture while the pipeline runs. Processing requests are queued in order, with one
pipeline invocation at a time; each invocation filters transcription, summarization and
publishing to the selected recording. Failed jobs remain available for retry. With automatic
processing disabled, saved recordings wait for an explicit processing request.

Active captures and mixes live in hidden `.recording-*` folders under `~/Documents/Recordings`.
Only after audio and metadata have finished writing is the folder renamed to its final name,
so the pipeline cannot import a live capture. If saving fails or the app exits unexpectedly,
the raw files remain in that hidden folder for recovery (Finder: **Command–Shift–.**).

The panel uses native macOS popover vibrancy, grouped surfaces and a circular recording
control. A segmented picker switches between agenda and recent recordings. Recording controls
and footer stay visible while content scrolls within the available screen height. History
distinguishes a confirmed publication from a completed run, a failure, or a run with nothing
pending. Published destinations are saved beside each recording as `publication.json` (or
`<media-name>.publication.json` for OBS). If an older log has lost its link, the app recovers
it from the pipeline database through a read-only lookup; this does not rerun processing.

Run the regression checks with full Xcode selected:

```sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer swift test
```

---

## File layout

Recordings land in `~/Documents/Recordings/{YYYY-M-D}-{HHMM}[-{meeting}]/`:

```
desktop.caf    raw mono system audio  (flushed continuously while recording)
mic.caf        raw mono microphone    (flushed continuously while recording)
audio.m4a      stereo AAC mix — desktop = L, mic = R (produced on Save; raw files kept)
transcript.md  diarized Markdown transcript (if transcription ran)
```

CAF (not WAV) is used for the raw files so long meetings don't hit the 4 GB WAV ceiling.

---

## Project structure

```
Sources/Recorder/
  RecorderApp.swift          MenuBarExtra scene + app delegate adaptor
  AppDelegate.swift          .accessory activation policy; notification setup
  RecorderModel.swift        @Observable state machine; owns captures, monitors, meetings
  Preferences.swift          typed UserDefaults wrapper (name, silence, auto-transcribe)
  SystemAudioTap.swift       process tap + aggregate + IOProc → desktop.caf; watchdog
  FloatRingBuffer.swift      lock-free SPSC ring buffer (realtime-safe capture path)
  MicCapture.swift           AVAudioEngine input tap → mic.caf
  AudioMonitors.swift        RMS → dBFS metering + dual-channel silence monitor
  StereoMixer.swift          align + resample + interleave (L=desktop, R=mic) + AAC → m4a
  PipelineRunner.swift       runs the local pipeline and reports progress
  PublicationStore.swift     finds and keeps published note links
  TeamsCallObserver.swift    detects Teams calls from microphone activity
  CalendarAccess.swift       EventKit: full-access auth, meetings-around-now
  NotificationManager.swift  meeting-end alert + "Stop Recording" action
  RecordingsLibrary.swift    reads ~/Documents/Recordings for the past-recordings list
  RecorderPanel.swift        the menu-bar .window panel: controls, meters, meetings, settings
  Shared.swift               small shared types/helpers
docs/research-notes.md       SDK-verified API rationale behind the design
```

---

## Out of scope (possible future work)

- Re-encoding the kept raw files to Opus/`.ogg` (the raw `.caf` files make this lossless).
- Continuous clock-drift slope correction for multi-hour recordings (sub-100 ms residual drift
  is acceptable for personal use).
- Acoustic echo cancellation (assumes headphones; AEC would muddy the deliberate hard channel
  separation).

---

## License

[MIT](LICENSE). Original work © Tobias Lütke, changes © Vítor Alexandre.
