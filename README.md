# claude-skill-voice

Voice-to-text input skill for Claude Code. Records audio from your microphone, transcribes locally with [local-transcribe](https://github.com/jewzaam/local-transcribe), and feeds the transcript back as your prompt.

## Prerequisites

- Python 3 with `tkinter` (used by local-transcribe for the recording GUI)
  - **Fedora**: `sudo dnf install python3-tkinter`
  - **Ubuntu/Debian**: `sudo apt install python3-tk`
  - **Windows/macOS**: included with standard Python
- A working microphone

## Installation

Clone (or add as a git submodule) into your Claude Code skills directory:

```bash
# As a submodule in your global skills directory
cd ~/.claude/skills
git submodule add https://github.com/jewzaam/claude-skill-voice.git voice
```

Then install:

```bash
cd ~/.claude/skills/voice
make install
```

This creates a virtual environment at `~/.claude/claude-skill-voice/venv/` and installs [local-transcribe](https://github.com/jewzaam/local-transcribe) into it.

## Usage

In a Claude Code session, type:

```
/voice
```

A GUI window appears with **Cancel**, **Pause**, and **Done** buttons. Speak into your microphone, then press **Done** (or hit Enter). The audio is transcribed locally and the resulting text is treated as if you had typed it.

### Keyboard shortcuts

| Key     | Action         |
|---------|----------------|
| Enter   | Done recording |
| Space   | Pause/Resume   |
| Escape  | Cancel         |

### Whisper model selection

The skill uses the `small` model by default. You can request a different model when invoking `/voice` by telling Claude which model to use:

- `tiny` -- fastest, least accurate
- `base` -- fast, good accuracy
- `small` -- default balance of speed and accuracy
- `medium` -- slower, more accurate
- `large` -- slowest, most accurate

The first run downloads the selected model automatically (requires internet).

### Listing audio devices

```bash
~/.claude/claude-skill-voice/venv/bin/local-transcribe devices
```

On Windows:
```bash
~/.claude/claude-skill-voice/venv/Scripts/local-transcribe.exe devices
```

## License

Apache License 2.0. See [LICENSE](LICENSE).
