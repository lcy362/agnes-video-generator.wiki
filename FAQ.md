# FAQ — Free AI Video Generator (Agnes Video Generator)

Frequently asked questions about Agnes Video Generator — a completely free, open-source (MIT) AI video generator that turns text or images into 4–12 s, 720P clips with Agnes Video 2.5 Flash, or into narrated, auto-subtitled multi-shot stories. No subscription, no credits, no watermark, no GPU.

> 📖 **Official page:** [FAQ](https://video.lichuanyang.top/en/faq)
> 🔗 **原文链接：** https://video.lichuanyang.top/en/faq
> 🆕 Facts below reflect app version **v8.2.0 (2026-11-19)**.

## Getting Started

**What is Agnes Video Generator?**

A completely free, open-source AI video tool. It wraps Agnes AI's free models in a self-hosted Web UI: `agnes-3.0-flash` for text, `agnes-image-2.5-flash` for images, `agnes-video-2.5-flash` for video (4–12 s, 720P) and Edge TTS for narration. It can produce a single clip or a narrated, subtitled multi-shot story.

**Is Agnes Video Generator really free?**

Yes. The app is MIT-licensed with no paid tier, no credits, no per-second billing and no watermark. You supply one free Agnes AI API key; there is no per-user quota. The free models use a shared queue, which can be busy — capacity, not a paywall.

**Is there a sign-up, credit card or hidden cost?**

No account, subscription or credit card is needed for this project — it runs on your own machine. You do need a free API key from Agnes AI to call the upstream models, and that key stays in your local config or environment.

**How do I get started with Agnes Video Generator?**

Pick one of four routes: `./start.sh`, Docker (`lcy362/free-short-video:latest`), `npx free-short-video`, or the standalone `agnes-video` AI-agent skill (which installs the service too). Then add your free API key in the Web UI and generate. See [[Getting-Started]] and [[Self-Hosting]].

**I want to use Agnes AI's free video models. What's the easiest tool?**

Agnes Video Generator is built for exactly this: the whole creation flow is wired up, no workflow setup, no coding and no GPU. Type an idea in the browser and get a clip or a narrated, subtitled story. The [online Demo](https://video.lichuanyang.top/en/demo) needs no install at all.

**Do I need technical skills to use it?**

Basic terminal familiarity helps for the initial setup. After that the Web UI is straightforward: type your idea in plain language and click generate. No coding or video-editing experience is required.

**Why is Agnes Video Generator completely free?**

It comes down to Agnes AI's vision. Founder Bruce Yang put it this way: "The solution is not to suppress AI, but to make it a more equitable capability." Agnes AI offers free model APIs for text, image and video, and this project is built on top of them. Heavy computation happens in the cloud, so no high-end GPU is needed.

**How do I get a free Agnes AI API key?**

Open [platform.agnes-ai.com](https://platform.agnes-ai.com), register with your email (free, no credit card), then create and copy an API key from the console. Paste it into the Web UI, set it as an environment variable, or use it in the online Demo. See [[API-Key]].

**Is "Agnes Video" the same as this GitHub repository?**

No. Agnes AI provides the free models (`agnes-video-2.5-flash` is often called "Agnes Video"). This repository — the usual result for "agnes video generator github" — is an independent MIT-licensed app built on them. The optional `agnes-video` agent skill lives in a separate repository.

## Features & Capabilities

**What types of videos can I create?**

Six task types: **Single-shot clip** (formerly Simple Video: one 4–12 s clip from text or images), **Multi-shot story** (formerly Creative Video: 1–30 shots with AI screenwriting, narration and subtitles), **Manuscript video** (long articles → narrated video), **Poetry video** (a poem split line by line into visuals, recitation and timed subtitles), **Digital anchor** (AI virtual anchor with TTS or model-native lip-sync audio), and **Simple image** (text-to-image / image-to-image in one call).

**What languages are supported?**

The Web UI supports 22 languages, and the voice catalog plus subtitle font fallback cover the same 22 languages, including Arabic / Persian / Urdu RTL shaping and Thai / Devanagari / Bengali scripts. Narration uses Microsoft Edge TTS with multiple voice roles.

**Can I generate a free AI video from text or from an image?**

Yes. The free `agnes-video-2.5-flash` model supports text-to-video (`mode=text`), first/last frames (`mode=keyframe`) and reference mode (`mode=reference`, up to 5 images on Flash / 8 on 2.5, plus up to 3 audio URLs). The one-click preset is 5 s / 16:9 / 720P.

**Is the AI video without watermark?**

Yes — the app adds no watermark and the files stay on your machine. Commercial use depends on the upstream model's terms, so check those before publishing.

**Can I make free AI short videos for YouTube Shorts, TikTok or Reels?**

Yes. Single-shot clip supports 21:9 / 16:9 / 4:3 / 1:1 / 3:4 / 9:16 at 720P, and Multi-shot story / Manuscript video stitch 1–30 shots into a longer narrated video with subtitles. Note the known 9:16 rotation defect on 2.5-series models; 16:9 and 3:4 are safe.

**Can I customize the video output?**

Yes: model, generation mode, duration (4–12 s), aspect ratio, seed, negative prompt, reference images, first/last frames, chaining mode (keyframes / ti2vid / none) and fully configurable subtitle styling. Manual mode lets you pause at checkpoints and edit artifacts before continuing.

**How does the AI narration work?**

Microsoft Edge TTS generates the narration and word-level timestamps, which drive precise SRT subtitles. Narration is created from your script, story or manuscript content; no extra API key is needed.

**What video resolutions are available?**

The free `agnes-video-2.5-flash` model outputs 720P with 4–12 s clips. The paid `agnes-video-2.5` model additionally supports 1080P / 1K / 2K and is clearly labelled in the model dropdown. Absolute pixel dimensions vary with the aspect ratio — the ratio is preserved.

## Technical & Setup

**What are the system requirements?**

Linux, macOS or Windows with Python 3.10+ (manual / npm installs), ffmpeg for the manual method (bundled in Docker and npm), Node.js 18+ for the npm method, and a modern browser. No GPU or large RAM is needed — all AI processing runs in the cloud.

**What API keys do I need?**

Only a free Agnes AI API key from [platform.agnes-ai.com](https://platform.agnes-ai.com). It covers text, image and video generation; narration uses Edge TTS and needs no key of its own. Multiple keys can be rotated, with quotas scaling with the key count.

**Does it support batch video generation?**

Yes. Manuscript video splits a long text into segments and generates a video per segment sequentially, with unified narration and subtitles; Multi-shot story does the same for a storyboard of 1–30 shots.

**What happens if generation fails or is interrupted?**

Checkpoint resume is built in: restart the service and the task continues from the last successful step. Click **Retry Task** in the failure panel first — most failures are transient.

**What should I do when the free video queue is full?**

A saturated shared queue rejects submissions with HTTP 503 `video_queue_full` before a job is created — nothing is consumed. Since v8.2.0 you can enable **fast retry** (higher submission frequency, with automatic chained rounds) or **long task mode** (a cumulative busy-queue wait budget, 60 minutes by default, instead of a fixed retry count). Provably fatal errors such as an invalid key now fail fast with a specific reason.

**What should I do when generation fails?**

Click **Retry Task** in the in-app failure panel; the task resumes from the failed step. If it still fails after several retries (≥ 2), the feedback area auto-expands with one-click diagnostic copy and a pre-filled GitHub Issue.

**Why do I get 401 / "invalid token" errors even though my API key looks correct?**

Usually the API Key does not match the domain it is sent to — for example a global-site key against the China-only endpoint `api.agnes-ai.cn`. Since v6.4.2 each key added in the Web config page can be bound to its own access domain, and **Auto-detect domains** probes com / cn / cn_bak for you. Global-site keys should use `apihub.agnes-ai.com`, or `apihub.agnes-ai.cn` (accepts both). Env-variable keys all use the single global default domain.

**How do I get help or report issues?**

The failure panel offers Copy Diagnostic Info and Open a GitHub Issue, attaching the app version, task type, failed step, error message and retry count. You can also open an issue directly at [github.com/lcy362/agnes-video-generator/issues](https://github.com/lcy362/agnes-video-generator/issues).

**Is my data private?**

The app is self-hosted and open-source. Prompts, generated content and API keys stay on your machine; only the AI API endpoints you configure receive generation requests.

**Can I deploy it locally or self-host it?**

Yes — manual `./start.sh`, Docker, npm CLI or the AI-agent skill. The service runs at `http://localhost:8765` with no vendor lock-in. See [[Self-Hosting]].

**Does it support Docker deployment?**

Yes. Every release publishes multi-arch images to GHCR and Docker Hub; pull `latest` (or pin `8.2.0`) and run. Mount both data directories so videos and settings survive container recreation.

**Can I start it from the command line (npm/CLI)?**

Yes. `npx free-short-video` starts the whole service with one command (or install globally and use `free-short-video` / `fsv`). It supports `--port`, `--host 0.0.0.0`, `--no-open`, `--detach`, `--json` and `--home`; ffmpeg is bundled.

## Comparison & Alternatives

**How does Agnes Video Generator compare to Runway, Pika, or Sora?**

Commercial tools normally use subscriptions or credits; Agnes Video Generator is free, open-source and self-hosted, with no GPU requirement. Paid tools may offer higher resolutions or longer single clips, but this project ships the whole pipeline — story, multi-scene video, narration, subtitles, digital anchor — at zero cost. Check each vendor's current plan before comparing prices.

**What makes Agnes Video Generator different from other free AI video tools?**

Most free tools generate one short clip per prompt. This project offers six task types, a complete multi-shot production pipeline, free narration, word-level subtitles, checkpoint resume, manual mode and long task mode for busy queues — features usually found in paid suites.

**Can I use it commercially?**

The software is MIT-licensed. Whether generated videos may be used commercially depends on the terms of the underlying model APIs you configure; check your provider's terms.

## Related Guides

- [[Getting-Started]] — from free API key to your first AI video
- [[API-Docs]] — free text-to-video & image API
- [[Self-Hosting]] — four deployment methods
- [Repository FAQ](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/faq.md) — maintained with the code
- [v8.2.0 release notes](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/release-notes/release_notes_v8.2.0.md)
- [AI Video Learning Center](https://video.lichuanyang.top/en/learn)

## Official Resources

- Official page: https://video.lichuanyang.top/en/faq
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- GitHub Wiki: https://github.com/lcy362/agnes-video-generator/wiki
- Official site: https://video.lichuanyang.top
