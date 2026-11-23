# Agnes Model API Guide

> ⚠️ **This page has moved.** The official website now serves this content at **[Video Generation API](https://video.lichuanyang.top/en/api-docs)**. The corresponding wiki page is [[API-Docs]].
> 🔗 **New official page:** https://video.lichuanyang.top/en/api-docs

Call the Agnes video model directly via HTTP — no third-party tools, complete Python examples included.

## Prerequisites

Before calling the API, you need:

- A valid Agnes API Key (obtain from Agnes Cloud Platform)
- Basic HTTP request knowledge (Python examples provided, any language works)

## API Endpoint

The Agnes open API base URL is `https://apihub.agnes-ai.com`. The standard flow: a POST to create a task, then polling until done, then reading `video_url` from the response.

```
POST https://apihub.agnes-ai.com/v1/videos
```

## Authentication

All API requests require Bearer Token authentication in the header:

```
Authorization: Bearer YOUR_API_KEY
```

## Complete Python Example

A complete Python example — submit task, poll status, get video:

```python
import requests, time

API_KEY = "your-api-key"   # get it free at platform.agnes-ai.com
BASE = "https://apihub.agnes-ai.com"
MODEL = "agnes-video-2.5-flash"

headers = {"Authorization": f"Bearer {API_KEY}"}
resp = requests.post(f"{BASE}/v1/videos", headers=headers, json={
    "model": MODEL,
    "prompt": "A white fox walking in a misty bamboo grove at dawn",
    "mode": "text",
    "seconds": "5",                 # 4-12 s
    "size": "720P",
    "aspect_ratio": "16:9",
})
resp.raise_for_status()
video_id = resp.json().get("video_id") or resp.json().get("task_id")

# Poll the task until done (2.5-series tasks need model_name)
while True:
    r = requests.get(f"{BASE}/agnesapi", headers=headers,
                     params={"video_id": video_id, "model_name": MODEL}).json()
    if r["status"] == "completed":
        print("Video URL:", r["video_url"]); break
    if r["status"] == "failed":
        raise RuntimeError(r.get("error", "generation failed"))
    time.sleep(30)
```

## Don't Want to Write Code?

All of the API calls above — authentication, parameter assembly, status polling, error retries — are already handled for you by Agnes Video Generator. Just open your browser, type your idea, and generate videos with one click. It is the simplest way to use the Agnes video model.

## Official Resources

- Official page: https://video.lichuanyang.top/en/api-docs
- GitHub repo: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top
