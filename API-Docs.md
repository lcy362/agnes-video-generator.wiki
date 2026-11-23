# Video Generation API: Free AI Video & Image API

Turn text into video in three steps: submit a task, poll its status, then download the result. Free, no GPU, developer-friendly.

> 📖 **Official page:** [Video Generation API](https://video.lichuanyang.top/en/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/en/api-docs

The Agnes open API (Base URL: `https://apihub.agnes-ai.com`) gives programmatic access to free video and image models. The current video model is **`agnes-video-2.5-flash`** (4–12 s, 720P); the image model is **`agnes-image-2.5-flash`**. The older `agnes-video-v2.0` / `agnes-image-2.1-flash` channels have been retired, and their `width` / `height` / `num_frames` request format no longer applies. Authenticate with a Bearer token. The app's local token bucket paces requests at about 16/min per key; the free shared queue may reject submissions with `503 video_queue_full` — a rejection creates no job and consumes nothing.

> Looking for **this application's REST API** (tasks, progress, config, resume)? See the [repository API reference](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/api.md).

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/v1/videos` | Create a video task. Body: `model`, `prompt`, `mode` (`text` / `keyframe` / `reference`), `seconds` (`"4"`–`"12"`), `size` (`720P`), `aspect_ratio`, `seed`, plus mode-specific media fields. Returns `id` / `video_id` / `task_id` — **poll with `video_id`**. |
| GET | `/agnesapi?video_id=<id>&model_name=<model>` | Global-site polling endpoint; returns status, progress, failure reason and `video_url` when done. 2.5-series tasks need `model_name`. |
| GET | `/v1/videos/<id>` | China-site query endpoint (200 + `metadata.url`); the global site may answer `400 task_not_exist` for these tasks. |
| POST | `/v1/images/generations` | Synchronous text-to-image / image-to-image with `agnes-image-2.5-flash`. |
| GET | `/v1/models` | List available text, image and video model ids. |

## API Features

- Completely free for the Flash models; no GPU or credit card needed
- One key for text, image and video models
- Async video jobs with polling; inference has an upstream ~15-minute hard cut-off
- Prompts in Chinese and many other languages
- Six aspect ratios (21:9 / 16:9 / 4:3 / 1:1 / 3:4 / 9:16), 4–12 s at 720P
- `keyframe` mode accepts `first_frame` / `last_frame`; `reference` mode accepts up to 5 images on Flash (8 on 2.5) and up to 3 public audio URLs

## Quick Start Example

```python
# Step 1 — create a free video job with the current 2.5 Flash parameters
import requests, time

API_KEY = "your-api-key"   # free at platform.agnes-ai.com
BASE = "https://apihub.agnes-ai.com"
MODEL = "agnes-video-2.5-flash"
headers = {"Authorization": f"Bearer {API_KEY}"}

resp = requests.post(f"{BASE}/v1/videos", headers=headers, json={
    "model": MODEL,
    "prompt": "A white fox walking in a misty bamboo grove at dawn",
    "mode": "text",
    "seconds": "5",
    "size": "720P",
    "aspect_ratio": "16:9",
})
resp.raise_for_status()
data = resp.json()
video_id = data.get("video_id") or data.get("task_id") or data.get("id")

# Step 2 — poll the task until done (always use video_id)
while True:
    r = requests.get(f"{BASE}/agnesapi", headers=headers,
                     params={"video_id": video_id, "model_name": MODEL}).json()
    if r["status"] == "completed":
        print("Video URL:", r["video_url"]); break
    if r["status"] == "failed":
        raise RuntimeError(r.get("error", "generation failed"))
    time.sleep(30)
```

## Quick Parameter Reference (2.5 Flash)

| Parameter | Value |
| --- | --- |
| Video model | `agnes-video-2.5-flash` (free) / `agnes-video-2.5` (paid, 1080P / 1K / 2K) |
| Image model | `agnes-image-2.5-flash` |
| `mode` | `text` / `keyframe` / `reference` |
| `seconds` | `"4"`–`"12"`, default `"5"` |
| `size` | `720P` fixed on Flash |
| `aspect_ratio` | `21:9` / `16:9` / `4:3` / `1:1` / `3:4` / `9:16` (9:16 has an upstream rotation defect) |
| Media fields | `first_frame` / `last_frame` (keyframe), `images` / `audios` / `videos` (reference) |
| Narration & subtitles | Provided by the self-hosted app via Edge TTS, not by this raw API |
| Quota | Free, no per-user quota; shared queue can return `503 video_queue_full` |

## Conclusion

Call `GET /v1/models` for current model ids, `POST /v1/videos` with the 2.5-series parameters, then poll with `video_id` to fetch the clip. For narration, subtitles, multi-shot stories, checkpoint resume and queue handling, use the [self-hosted app](https://github.com/lcy362/agnes-video-generator) instead of re-implementing them.

## Related Guides

- [[API-Key]] — Get a Free API Key
- [[Self-Hosting]] — Self-Hosting Guide
- [[FAQ]] — Frequently asked questions
- [[Prompt-Examples-Simple]] — Single-shot clip prompt examples
- [Repository API reference](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/api.md)

## Official Resources

- Official page: https://video.lichuanyang.top/en/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top
