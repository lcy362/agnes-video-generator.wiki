> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fa)

# Video-API: Gratis AI-video- en beeld-API

Met twee regels request verander je tekst in video: taak indienen → status pollen → video ophalen. Gratis, geen GPU nodig, ontwikkelaarsvriendelijk.

De Agnes open API (Base URL is https://apihub.agnes-ai.com) biedt programmeertoegang tot gratis video- en beeldmodellen. De typische werkwijze: eerst POST om een taak aan te maken, dan de status pollen tot deze klaar is, en tot slot het resultaat downloaden van de geretourneerde video_url. Volledig met Bearer-authenticatie, limiet van 16 requests per minuut, en bij een 429 volgt automatisch exponentiële backoff met hertoging.

> 📖 **Official page:** [Video-API: Gratis AI-video- en beeld-API](https://video.lichuanyang.top/nl/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/nl/api-docs

## API-eindpunten

| Method | Endpoint | Beschrijving |
| --- | --- | --- |
| POST | /v1/videos | Maakt een videotaak. Aanrader body: model, prompt, width/height, num_frames, frame_rate. |
| GET | /agnesapi | Poll de status met video_id; geeft status, progress en video_url. |
| POST | /v1/images/generations | Maakt een beeldtaak met agnes-image-2.5-flash. |
| GET | /v1/models | Lijst voorhanden modellen (tekst, beeld, video) met model_id. |

## API-functies

- Helemaal gratis, geen GPU nodig
- Een slot voor tekst, beeld en video
- Asynchrone taken, polling om de 30 s (max 15 min)
- Prompts in het Nederlands en meerdere talen
- Resolutie, frames en duur selecteerbaar tot 720p
- 15 verzoeken/min met automatische backoff

## Snelstartvoorbeeld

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

## Conclusie

Agnes API laat elke developer echte, gratis videogeneratie in een app steken. Check /videos/models, post een taak en poll het resultaat. Met de limietkar eg hierboven sta je snel op.

## Official Resources

- Official page: https://video.lichuanyang.top/nl/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top