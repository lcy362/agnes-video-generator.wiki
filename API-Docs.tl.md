> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fa)

# API ng video: libren AI pool na naghinwa ng video at imahe

Gumamit ng dalawang linya ng kahilingan upang i-convert ang teksto sa isang video: Isumite ang gawain → Poll status → Kunin ang video. Libre, walang graphics card, at magiliw sa developer.

Binuksan ng Agnes ang API (ang Base URL ay https: / /apihub.agnes-ai.com), na nagbibigay ng mga interface ng programming para sa mga libreng modelo ng video at larawan. Ang karaniwang paggamit ay: lumikha muna ng isang gawain sa POST, pagkatapos ay i-poll ang katayuan hanggang sa makumpleto, at sa wakas ay i-download ang isang pelikula mula sa ibinalik na video_url. Ang buong proseso ay sertipikado ng Bearer, at ang limitasyon sa bilis ay 16 na beses bawat minuto. Kung tumama ka sa 429, awtomatikong mag-exponentially backoff at subukang muli.

> 📖 **Official page:** [API ng video: libren AI pool na naghinwa ng video at imahe](https://video.lichuanyang.top/tl/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/tl/api-docs

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | /v1/videos | Lumilikha ng video task (model, prompt, width/height, num_frames, frame_rate). |
| GET | /agnesapi | Kınapino sa video_id; ibinalik ang status, progress at video_url. |
| POST | /v1/images/generations | Gumagawa ng imahe laktad ng agnes-image-2.5-flash. |
| GET | /v1/models | Listahan ng text, image, video models na may id. |

## API Features

- Wala maskaring libre, walang GPU
- Isang susi para text, imahe at video
- Asynchron status tuwing 30 s (hanggang 15 minuto)
- Prompt sa Tagalog at iba pa
- Sukat, frames at tagal mapipili hanggang 720p
- Limitadong 15 row/minuto at auto backoff

## Quick Start Example

```python
# Step 1 — create a video job
import requests, time

API_KEY = "your-api-key"   # get it free at platform.agnes-ai.com
BASE = "https://apihub.agnes-ai.com"

headers = {"Authorization": f"Bearer {API_KEY}"}
resp = requests.post(f"{BASE}/v1/videos", headers=headers, json={
    "model": "agnes-video-2.5-flash",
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

## Konklusyon

Ang API Agnes ay siya na para sa bawat developer na masobambahang libreng video. Tingnan ang /v1/models, magpadala sa /videos/-, mata posulis. Limitado ang évidence pero mabilis ka magsisimula.

## Official Resources

- Official page: https://video.lichuanyang.top/tl/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top