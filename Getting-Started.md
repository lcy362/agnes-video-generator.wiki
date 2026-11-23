# Getting Started: How to Generate a Free AI Video

From registering for a free Agnes AI API key to generating your first free AI video — a few minutes, no credit card, no GPU.

> 📖 **Official page:** [Getting Started: How to Generate an AI Video](https://video.lichuanyang.top/en/guides/getting-started)
> 🔗 **原文链接：** https://video.lichuanyang.top/en/guides/getting-started

Agnes Video Generator runs on Agnes AI's free models: `agnes-3.0-flash` for text, `agnes-image-2.5-flash` for images and `agnes-video-2.5-flash` for video — **4–12 s clips at 720P**, with six aspect ratios. Narration uses free Edge TTS. The retired `agnes-video-v2.0` / `agnes-image-2.1-flash` channels are no longer used. All you need is one free API key.

## A typical generation flow

**1. Get your free key**

Sign up at [platform.agnes-ai.com](https://platform.agnes-ai.com) (no credit card needed) and generate your API key from the console. See [[API-Key]] for detail.

**2. Pick an entry point**

Use the [online Demo](https://video.lichuanyang.top/en/demo) for a quick browser-only clip, the [Web Studio](https://video.lichuanyang.top/en/studio) for multi-scene creation, the self-hosted app for the full six task types, or the [API docs](https://video.lichuanyang.top/en/api-docs) to integrate into your own application. See [[Self-Hosting]] for the four install methods.

**3. Choose a task type and write your prompt**

In the self-hosted app: **Single-shot clip** (one 4–12 s video from text, an image or first/last frames), **Multi-shot story** (1–30 shots with narration and subtitles), **Manuscript video**, **Digital anchor**, **Poetry video** or **Simple image**. The one-click single-shot preset is `agnes-video-2.5-flash` / 5 s / 16:9 / 720P. Describe the scene, subject, motion and camera in plain language — the more specific, the closer the result.

**4. Generate, wait and download**

Submit the job; a single clip is usually ready in a few minutes. Preview and download the 720P output. If the free shared queue is busy (HTTP 503 `video_queue_full`), nothing is consumed: v8.2.0 offers fast retry and long task mode on the progress page instead of manual off-peak retries.

## Which entry point should you start from?

| Entry point | Best for |
| --- | --- |
| **Online Demo** | Fastest: type a prompt and generate videos and images in the browser, no install. |
| **Web Studio** | A richer browser suite with multi-scene short videos. |
| **Self-hosted app (this repository)** | All six task types, TTS narration, subtitles, manual mode, checkpoint resume, long task mode. |
| **AI-agent skill** | Install the `agnes-video` skill once, then describe the outcome you want. |
| **HTTP API** | Call the Agnes models directly from your own application. |

## Free, with a shared queue rather than a quota

There is no per-user quota and no paid tier. The app paces requests with a local token bucket (about 16 requests/min per key, scaling with the number of keys), and the upstream free models share an inference queue that can be saturated for 10+ minutes. Rejected submissions are free; fast retry and long task mode (v8.2.0) handle the wait. Free video output is 4–12 s at 720P; the paid `agnes-video-2.5` model supports 1080P / 1K / 2K and is labelled in the dropdown.

## What to learn next

- [Get a free API key](https://video.lichuanyang.top/en/guides/api-key)
- [[Guide-Prompt-Tips]] — better prompts for each mode
- [[API-Docs]] — free text-to-video & image API
- [[FAQ]] — free AI video questions
- [[Self-Hosting]] — manual / Docker / npm / AI Agent
- [Try the Demo now](https://video.lichuanyang.top/en/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/en/guides/getting-started
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top
