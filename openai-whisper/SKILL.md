---
name: openai-whisper
description: "Local speech-to-text with the Whisper CLI (no API key)."
---

# Whisper (CLI)

Use to transcribe audio locally.

## Quick start

```bash
# Transcribe an audio file
whisper path/to/audio.mp3

# Specify model
whisper path/to/audio.mp3 --model medium

# Output as text only
whisper path/to/audio.mp3 --format text
```

## Notes

- Models download to `~/.cache/whisper/` on first run
- `base` model is the default on this install
- Use smaller models for speed, larger for accuracy
- Available models: tiny, base, small, medium, large

## Installation

```bash
# npm
npm install -g @anthropic-ai/whisper-cli

# Or use pip
pip install openai-whisper
```
