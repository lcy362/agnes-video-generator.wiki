> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fa)

# API video: API gratuita per generare video e immagini con l'AI

Utilizza due righe di richiesta per convertire il testo in un video: invia un'attività → interroga lo stato → recupera il video. Gratuito, senza scheda grafica e amichevole per gli sviluppatori.

Agnes Open API (l'URL di Base è https: / /apihub.agnes-ai.com), che fornisce un'interfaccia di programmazione per modelli video e immagini gratuiti. L'uso tipico è: creare prima un'attività POST, quindi interrogare lo stato fino al completamento e infine scaricare un film dall'url video_restituito. L'intero processo è certificato da Bearer e il limite di velocità è di 16 volte al minuto. Se colpisci il 429, l'indice si ritirerà automaticamente e riproverà.

> 📖 **Official page:** [API video: API gratuita per generare video e immagini con l'AI](https://video.lichuanyang.top/it/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/it/api-docs

## Endpoint API

| Method | Endpoint | Descrizione |
| --- | --- | --- |
| POST | /v1/videos | Crea un task video (model=agnes-video-2.5-flash, prompt, width/height, num_frames, frame_rate). |
| GET | /agnesapi | Controlla lo stato con video_id: status, progress e video_url al termine. |
| POST | /v1/images/generations | Crea un task immagine con agnes-image-2.5-flash, prompt e size. |
| GET | /v1/models | Elenco dei modelli testo/immagine/video disponibili con i loro id. |

## Funzionalità API

- Completamente gratuito, senza GPU
- Un solo token per testo, immagini e video
- Task asincron testimonianza (30s, fino a 15 min)
- Prompt in italiano e molte altre lingue
- Risoluzione, frame e durata selezionabili fino a 720p
- Limite 15 richieste/minuto con backoff automatico

## Esempio rapido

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

## Conclusione

L'API Agnes ti permette di aggiungere generazione video reale e gratuita a qualsiasi app. Guarda /v1/models, invia un POST a /videos e fai poll del risultato.

## Official Resources

- Official page: https://video.lichuanyang.top/it/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top