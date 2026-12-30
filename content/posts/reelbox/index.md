---
title: "reelbox: the reel inbox your agent can actually read"
slug: reelbox
date: 2026-12-30
draft: false
summary: "A self-hosted inbox for saved reels: link in, plain folder out — transcript, on-screen text, frames, and a summary that any agent (or human) can read without a server, a protocol, or an account."
tags: ["python", "whisper", "yt-dlp", "agents", "self-hosted"]
categories: ["Project notes"]
---

I save a lot of reels: recipes, tricks, a demo of something I'll definitely use later. They land in the usual graveyards — saves, DMs, bookmarks — and almost never come back out. So I built an inbox for them. The twist is in the output: not a database, not an API, not an MCP server. **A folder.**

## Why a folder?

Because folders are the one interface every tool already speaks. There's no server to run, no protocol to register, no schema to version — the record *is* the API. Point Claude, Codex, pi, or any agent at the repo and it reads `AGENTS.md` like an instruction manual: here's the catalog, here's a record, here's how to work it. And when I want to remember why I saved something, I read the exact same files.

Every interface I've added since — an agent skill, an HTTP serve for remote access — has been a read-only view on the same folder. That was the whole point: pick the storage format once, and let everything else be a lens on it.

## One command in, one record out

Saving is a single command, from the inbox directory:

```sh
.venv/bin/python _tools/add.py "https://www.instagram.com/reel/..." --note "why I saved this"
```

Under the hood, a small pipeline runs (Instagram first, but anything `yt-dlp` can grab works):

1. `yt-dlp` downloads the video
2. `whisper` transcribes the audio
3. `ffmpeg` pulls ~8 representative frames, and OCR reads the on-screen text
4. an LLM — any OpenAI-compatible endpoint — writes a summary
5. everything lands as a record:

```
reels/<date-slug>/
├── reel.md      note, timestamped transcript, on-screen text, summary
├── frames/      ~8 representative jpgs
└── meta.json    url, dates, model info
```

Duplicates are deduped by URL, and failures are recorded, never silent — a broken link leaves a trace instead of vanishing.

## The moment the folder won

Fast cuts defeat whisper. Some reels come back with a transcript that's half-garbled, and a hosted inbox service just shrugs at you. The folder version has the actual frame jpgs sitting right next to the transcript, so the agent doesn't shrug either: it *looks* at the video and repairs the record.

We ran a blind A/B against a hosted reel-inbox service on the same reels: the folder version caught and repaired a corrupted transcript using the frames. The API version couldn't, because the API never had eyes.

That's the design in one sentence: **store the evidence, not just the extraction.**

## What it costs

Almost nothing but disk. The only network traffic is the one-time video download, the model downloads (~2.5 GB on the GPU path; CPU-only boxes drop the extra), and my own LLM endpoint for summaries — and summaries still work if you skip that. No accounts anywhere, and the inbox data itself is local-only and gitignored.

The reel graveyard is now a folder my agents can read, with pictures. I'd call that a win for plain text.