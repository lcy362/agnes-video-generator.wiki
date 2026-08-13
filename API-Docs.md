# Video Generation API: Free AI Video & Image API

Turn text into video in two simple steps: submit a task, poll its status, then grab the result. Free, no GPU, developer-friendly.

> 📖 **Official page:** [Video Generation API](https://video.lichuanyang.top/en/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/en/api-docs

The Agnes open API (Base URL: `https://apihub.agnes-ai.com`) gives programmatic access to free video and image models. The standard flow is a POST to create a task, then polling until done, then reading `video_url` from the response. Authenticate with a Bearer token; the quota is 16 requests per minute with automatic exponential backoff on 429.

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/v1/videos` | Create a video generation task. Body: model (agnes-video-v2.0), prompt, width/height, num_frames, frame_rate. Returns a task id. |
| GET | `/agnesapi` | Poll a video task by video_id; returns status (pending/completed/failed), progress, and video_url when done. |
| POST | `/v1/images/generations` | Create an image generation task with model agnes-image-2.1-flash, a prompt and a size. |
| GET | `/v1/models` | List the available text, image and video models with their model ids. |

## API Features

- Completely free, no GPU or credit card needed
- One key for text, image and video models
- Async tasks polled every ~30s (up to 15 minutes)
- Prompts in Chinese and many other languages
- Selectable resolution, frames and duration up to 720p
- 16 requests/min rate limit with automatic backoff

## Quick Start Example

```python
# Step 1 — create a video job
import requests, time

API_KEY = "your-api-key"   # get it free at platform.agnes-ai.com
BASE = "https://apihub.agnes-ai.com"

headers = {"Authorization": f"Bearer {API_KEY}"}
resp = requests.post(f"{BASE}/v1/videos", headers=headers, json={
    "model": "agnes-video-v2.0",
    "prompt": "A white fox walking in a misty bamboo grove at dawn",
    "width": 1152, "height": 768,   # 16:9
    "num_frames": 121,              # ~5s @24fps
    "frame_rate": 24,
})
resp.raise_for_status()
video_id = resp.json().get("video_id") or resp.json().get("task_id")

# Step 2 — poll the task until done
while True:
    r = requests.get(f"{BASE}/agnesapi", headers=headers,
                     params={"video_id": video_id}).json()
    if r["status"] == "completed":
        print("Video URL:", r["video_url"]); break
    if r["status"] == "failed":
        raise RuntimeError(r.get("error", "generation failed"))
    time.sleep(30)
```

## Quick Parameter Reference

| Parameter | Value |
| --- | --- |
| Video model | agnes-video-v2.0 (text-to-video / image-to-video) |
| Max resolution | 720p (1152×768 @16:9 or 768×1152 @9:16) |
| Clip length | Up to 20 seconds (choose 5 / 10 / 15 / 18 / 20 s) |
| Frame rate | 24 fps; total frames = seconds × 24 (≈121 at 5 s) |
| Narration & subtitles | Generate with the presenter avatar mode (see "Narration & Subtitles") |
| Free quota | Completely free; about 16 requests / minute |

## Conclusion

Agnes API lets any developer plug real AI video generation into an app for free. Call `GET /v1/models` to see current model ids, `POST /v1/videos` to submit a task, then poll to fetch the clip. Combined with the rate-limit notes above, it is enough to ship quickly.

## Related Guides

- [Get a Free API Key](https://video.lichuanyang.top/en/guides/api-key)
- [Self-Hosting Guide](https://video.lichuanyang.top/en/guides/self-hosting)
- [FAQ](https://video.lichuanyang.top/en/faq)
- [Simple Video Prompt Examples](https://video.lichuanyang.top/en/guides/prompt-examples-simple)

## Official Resources

- Official page: https://video.lichuanyang.top/en/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top
