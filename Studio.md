# FreeShortVideo Studio — Web Studio (Creative Video Workshop)

Generate short videos online free with AI: enter an idea, AI splits it into 2–5 scenes, generates text-to-video clips, and concatenates them in your browser. No install, no GPU, no credit card — free Agnes API Key required.

> 📖 **Official page:** [FreeShortVideo Studio](https://video.lichuanyang.top/en/studio)
> 🔗 **原文链接：** https://video.lichuanyang.top/en/studio

**FreeShortVideo Studio** is a web-based AI short video generator: enter an idea, AI automatically splits it into 2-5 scenes, generates a 5-second video per scene, and concatenates them into a complete short video locally in your browser. Completely free, online, no install, no high-end GPU, no credit card — just add your free Agnes API Key.

## How to Generate a Short Video Online Free in 3 Steps

**1. Enter your idea**

Describe your video theme in one sentence, e.g. "A healing story of a stray kitten finding a warm home in the city." The more specific, the more coherent the scenes.

**2. AI splits scenes & generates**

AI splits your idea into 2-5 scenes and generates each clip with text-to-video (`agnes-video-2.5-flash`, 4–12 s, 720P), about 3-5 minutes per clip, in 16:9, 9:16 or 1:1. (The old `agnes-video-v2.0` channel has been retired.)

**3. Concatenate & download**

When all scenes are ready, the video is scaled to a unified resolution and concatenated locally (ffmpeg.wasm) into the final short video — one click to download.

## Why Generate Short Videos Online Free Here

- **Completely free** — just use a free Agnes API Key; no subscription, no credit card, no hidden fees.
- **Multi-scene stories** — AI screenwriter splits your idea into 2-5 scenes with coherent plot progression, producing more complete short videos.
- **No install, no GPU** — runs entirely in the browser. Generation happens in the cloud; nothing to install and no high-end graphics card.
- **Resume & task list** — projects and progress are saved in your browser. Interrupted tasks can be resumed anytime from where they stopped.
- **Automatic retry** — submissions retry with linear backoff on failure; polling recovers automatically, maximizing success for every scene.
- **Vertical-friendly** — 9:16 portrait output fits TikTok, YouTube Shorts, Instagram Reels, and other vertical short-video platforms.

## Web Studio vs. Local free-short-video Package

| Feature | FreeShortVideo Studio (Web) | free-short-video (npm / Docker local) |
| --- | --- | --- |
| Setup | No install — open in a browser | npm one-liner or Docker deploy |
| Where it runs | Cloud generation + local browser concat | Self-hosted on your machine |
| AI voiceover & subtitles | Not in v1, planned | Built-in Edge-TTS voiceover & subtitles |
| Best for | Creators who want zero-setup | Developers & self-hosters |
| Cost | Free (bring a free Agnes Key) | Free & open source (MIT) |

## FAQ

**Is FreeShortVideo Studio really free?** Yes, completely free. Just add a free Agnes API Key in the frontend (stored only in your local browser). No payment, no credit card.

**Do I need to install any software?** No. It is a pure web tool — open it in your computer or mobile browser and start.

**How long is the generated video?** AI splits your idea into 2-5 scenes, each producing a 5-second clip. The final video is about 10-25 seconds, ideal for social media.

**Does it support vertical (9:16) videos?** Yes. Choose 16:9 landscape, 9:16 portrait, or 1:1 square.

**Do I lose my task if I close the page?** No. The task list and progress are persisted in browser localStorage. Reopen the page and resume from where you left off.

## Official Resources

- Official page: https://video.lichuanyang.top/en/studio
- Open-source local version (GitHub): https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top
