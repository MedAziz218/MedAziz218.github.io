---
title: "reelbox: the reel inbox your agent can actually read"
slug: reelbox
date: 2026-12-30
draft: false
summary: "A self-hosted inbox for saved reels: link in, plain folder out. Transcript, on-screen text, frames and a summary that any agent (or human) can read, with no server, protocol or account."
tags: ["python", "whisper", "yt-dlp", "agents", "self-hosted"]
categories: ["Project notes"]
---

I save a lot of reels: recipes, tricks, a demo of something I'll definitely use later. They land in saves, DMs and bookmarks, and almost never come back out. So I built an inbox for them. The output is a folder, not a database or an API or an MCP server.

## Why a folder?

Folders are the one interface every tool already speaks. There's no server to run and no schema to version; the files themselves are the interface. Point Claude, Codex, pi or any agent at the repo and it reads `AGENTS.md` as its instructions: what the catalog is, how a record is shaped, what it can do with them. When I want to remember why I saved something, I read the exact same files.

The later additions (an agent skill, an HTTP serve for remote access) are just read-only views on the same folder. That was the point: pick the storage format once, and let everything else read it.

## One command in, one record out

Saving is a single command, from the inbox directory:

```sh
.venv/bin/python _tools/add.py "https://www.instagram.com/reel/..." --note "why I saved this"
```

Under the hood a small pipeline runs (Instagram first, but anything yt-dlp can grab works):

1. yt-dlp downloads the video
2. whisper transcribes the audio
3. ffmpeg pulls ~8 representative frames, and OCR reads the on-screen text
4. an LLM (any OpenAI-compatible endpoint) writes a summary
5. everything lands as a record:

```
reels/<date-slug>/
├── reel.md      note, timestamped transcript, on-screen text, summary
├── frames/      ~8 representative jpgs
└── meta.json    url, dates, model info
```

Duplicates are deduped by URL. Failures get recorded too, so a broken link leaves a trace instead of vanishing.

## The moment the folder won

Fast cuts defeat whisper. Some reels come back with a half-garbled transcript, and a hosted inbox service can't do much about it. Here the frame jpgs sit right next to the transcript, so the agent can look at the video and fix the record.

We ran a blind A/B against a hosted reel-inbox service on the same reels: the folder version caught and repaired a corrupted transcript using the frames. The API version couldn't, because the API never had eyes.

That's the whole idea: keep the evidence, not just the extraction.

## What it costs

Almost nothing but disk. The only network traffic is the one-time video download, the model downloads (~2.5 GB on the GPU path; CPU-only boxes drop the extra), and my own LLM endpoint for summaries. Summaries still work if you skip the LLM. No accounts anywhere, and the inbox data itself is local-only and gitignored.

The saved-reel graveyard is now a folder my agents can read, with pictures. I prefer it to yet another cloud service.