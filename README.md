# Recorder

A native macOS menu-bar app that records your meetings: the call on the left channel, your
microphone on the right. One click to start, one to save.

| Recording a meeting | Recent recordings |
|---|---|
| <img src="docs/images/recording.png" width="360" alt="Panel while recording"> | <img src="docs/images/recent.png" width="360" alt="Recent recordings"> |

## What it does

- **Keeps the two sides apart**, so it is always clear who was on the call and who was in the room.
- **Records Teams calls on its own**: it starts when Teams opens the microphone and stops when the call ends.
- **Knows your calendar.** Pick a meeting and the recording gets its name.
- **Survives crashes.** Audio is written to disk while you record.
- **Stops by itself** after a few minutes of silence.
- **Turns recordings into notes**, if you connect a local pipeline: transcription, summary and a note in Obsidian or Notion.

## Install

You need macOS 15 and Xcode 26.

```sh
./build.sh
open ./Recorder.app
```

macOS asks for the microphone, system audio, calendar and notifications on first use. Screen Recording is not needed.

## Use

Click the icon in the menu bar and press the red button, or pick a meeting from the list.
Recordings are saved in `~/Documents/Recordings`. The app is in Portuguese.

Turning recordings into notes needs Docker and a separate pipeline, which is not part of this repository.

## Privacy

The app sends nothing over the network. What happens to a recording after that depends on the pipeline
you connect. Tell people before you record them: in many places the law requires it.

## More

The [guide](docs/guide.md) covers how it works, permissions, the pipeline and the files it creates.

```sh
swift test    # needs Xcode's toolchain
```

## License

[MIT](LICENSE)
