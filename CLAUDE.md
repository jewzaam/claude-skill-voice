# CLAUDE.md

## Project Overview

Claude Code skill that provides voice-to-text input via `/voice`. Thin wrapper around [local-transcribe](https://github.com/jewzaam/local-transcribe) — this repo contains only the skill definition.

## Tech Stack

- **[local-transcribe](https://github.com/jewzaam/local-transcribe)** for recording + transcription (faster-whisper, sounddevice, tkinter GUI) — installed separately by the user via `uv` or `pipx`

## Project Structure

- `SKILL.md` — skill definition that Claude Code reads when `/voice` is invoked
- `Makefile` — placeholder for future targets

## Architecture Notes

- **local-transcribe is user-managed**: The user installs it globally via `uv tool install local-transcribe` or `pipx install local-transcribe`. This repo does not manage a venv or install dependencies.
- **stdout is the transcript**: local-transcribe prints `[BEGIN version=X.Y.Z]` before transcript text and `[END]` after, or `[CANCEL]` if the user cancels. All progress/status goes to stderr. Claude Code reads stdout as the user's input.
- **No code in this repo**: All recording, transcription, GUI, and chunking logic lives in [jewzaam/local-transcribe](https://github.com/jewzaam/local-transcribe). This repo is purely the Claude Code skill integration.

## Deployment

Installed in `~/.claude/skills/voice`. The skill is globally available across all Claude Code sessions.
