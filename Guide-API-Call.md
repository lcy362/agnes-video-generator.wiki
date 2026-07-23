# Agnes Model API Guide

Call the Agnes video model directly via HTTP — no third-party tools, complete Python examples included.

> 📖 **Official page:** [Agnes Model API Guide](https://video.lichuanyang.top/en/guides/api-call)
> 🔗 **原文链接：** https://video.lichuanyang.top/en/guides/api-call

## Prerequisites

Before calling the API, you need:

- A valid Agnes API Key (obtain from Agnes Cloud Platform)
- Basic HTTP request knowledge (Python examples provided, any language works)

## API Endpoint

```
POST
https://api.agnes-ai.com/v1/video/generate
```

## Authentication

All API requests require Bearer Token authentication in the header:

```
// Authorization header
Authorization: Bearer YOUR_API_KEY
```

## Request Body

Send a POST request with the following JSON parameters:

```json
{
  "prompt": "A cat walking through a neon-lit Tokyo alley",
  "duration": 5,
  "resolution": "1080p",
  "style": "cinematic",
  "narration": true,
  "narration_lang": "en",
  "subtitles": true
}
```

## Parameter Reference

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| prompt | string | Yes | Video description text (English or Chinese), recommended 20–200 chars |
| duration | number | No | Video duration in seconds, default 5, range 3–30 |
| resolution | string | No | Resolution: 720p / 1080p, default 1080p |
| style | string | No | Video style: cinematic / anime / realistic / abstract |
| narration | boolean | No | Generate AI narration, default false |
| narration_lang | string | No | Narration language: zh / en / ja / ko etc., requires narration=true |
| subtitles | boolean | No | Generate subtitles, default false |

## Complete Python Example

A complete Python example — submit task, poll status, get video:

```python
import requests

API_KEY = "your_api_key_here"
url = "https://api.agnes-ai.com/v1/video/generate"

headers = {"Authorization": f"Bearer {API_KEY}"}
payload = {
    "prompt": "A drone shot of a mountain lake at sunrise",
    "duration": 8,
    "resolution": "1080p",
}

resp = requests.post(url, json=payload, headers=headers)
task = resp.json()
print(f"Task ID: {task['task_id']}")

# Poll for result
status = requests.get(
    f"https://api.agnes-ai.com/v1/video/status/{task['task_id']}",
    headers=headers
)
print(status.json()['video_url'] if status.json().get('video_url')
      else "Still generating...")
```

## Don't Want to Write Code?

All of the API calls above — authentication, parameter assembly, status polling, error retries — are already handled for you by Agnes Video Generator. Just open your browser, type your idea, and generate videos with one click. It is the simplest way to use the Agnes video model.

## Official Resources

- Official page: https://video.lichuanyang.top/en/guides/api-call
- GitHub repo: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top
