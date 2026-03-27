---
name: summarize
description: "Summarize URLs or files with the summarize CLI (web, PDFs, images, audio, YouTube videos). Free to use with multiple AI providers."
---

# Summarize

Fast CLI to summarize URLs, local files, and YouTube links.

## Quick start

```bash
# Summarize a URL
summarize https://example.com/article

# Summarize a local file
summarize ./document.pdf

# Summarize with specific format
summarize https://example.com --format markdown
```

## Model + API Keys

Set the API key for your chosen provider:

**OpenAI:**
```bash
export OPENAI_API_KEY=sk-...
```

**Anthropic:**
```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

**xAI:**
```bash
export XAI_API_KEY=...
```

**Google:**
```bash
export GOOGLE_API_KEY=...
```

Default model is `claude-sonnet-4-20250514` if none is set.

## Useful Flags

- `--url <URL>`: Summarize a URL
- `--json`: Machine readable output
- `--fallback`: Fallback extraction if main method fails
- `--apify <token>`: Use Apify fallback if set

## Config

Optional config file: `~/.config/summarize/config.json`

Optional services:
- `--apify-token <token>`: for blocked sites
- `--youtube-transcript`: for YouTube fallback
