# CLAUDE.md

## Project Overview

Claude Code skill that provides voice-to-text input via `/voice`. Thin wrapper around [local-transcribe](https://github.com/jewzaam/local-transcribe) — this repo contains only the skill definition and install plumbing.

## Tech Stack

- **[local-transcribe](https://github.com/jewzaam/local-transcribe)** for recording + transcription (faster-whisper, sounddevice, tkinter GUI)
- **Makefile** for install/uninstall

## Project Structure

- `SKILL.md` — skill definition that Claude Code reads when `/voice` is invoked
- `Makefile` — creates venv at `~/.claude/claude-skill-voice/` and installs local-transcribe from GitHub

## Key Commands

```bash
make install    # create venv and install local-transcribe
make uninstall  # remove the venv
make help       # show available targets
```

## Architecture Notes

- **Skill home at `~/.claude/claude-skill-voice/`**: Durable directory with `venv/` inside it holding local-transcribe and its dependencies. SKILL.md references the binary at the venv path.
- **stdout is the transcript**: local-transcribe prints `[BEGIN version=X.Y.Z]` before transcript text and `[END]` after, or `[CANCEL]` if the user cancels. All progress/status goes to stderr. Claude Code reads stdout as the user's input.
- **No code in this repo**: All recording, transcription, GUI, and chunking logic lives in [jewzaam/local-transcribe](https://github.com/jewzaam/local-transcribe). This repo is purely the Claude Code skill integration.

## Deployment

Installed in `~/.claude/skills/voice`. The skill is globally available across all Claude Code sessions.
