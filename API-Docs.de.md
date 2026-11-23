> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fa)

# Video-API: Kostenlose KI-Video- und Bild-API

Verwenden Sie eine zweizeilige Anfrage, um Text in ein Video umzuwandeln: Aufgabe einreichen → Status abfragen → Video abrufen. Kostenlos, ohne Grafikkarte und entwicklerfreundlich.

Die Agnes Open API (Basis-URL ist https: / /apihub.agnes-ai.com) bietet eine Programmierschnittstelle für kostenlose Video-und Bildmodelle. Die typische Verwendung lautet: Erstellen Sie zuerst eine Aufgabe durch POST, abfragen Sie dann den Status, bis er abgeschlossen ist, und laden Sie schließlich einen Film von der zurückgegebenen video_url herunter. Der gesamte Bearer-Prozess ist zertifiziert, die Geschwindigkeitsbegrenzung beträgt 16 Mal pro Minute, und wenn Sie 429 treffen, wird der Index automatisch zurückgezogen und erneut versucht.

> 📖 **Official page:** [Video-API: Kostenlose KI-Video- und Bild-API](https://video.lichuanyang.top/de/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/de/api-docs

## API-Endpunkte

| Method | Endpoint | Beschreibung |
| --- | --- | --- |
| POST | /v1/videos | Erstellt eine Videoaufgabe. Body: model (agnes-video-2.5-flash), prompt, width/height, num_frames (Anzahl Frames), frame_rate. |
| GET | /agnesapi | Prüft den Status über video_id; liefert status (pending/completed/failed), progress und video_url. |
| POST | /v1/images/generations | Erstellt eine Bildaufgabe mit dem Modell agnes-image-2.5-flash, prompt und size. |
| GET | /v1/models | Listet verfügbare Text-, Bild- und Videomodelle mit ihren model_id auf. |

## API-Funktionen

- Komplett kostenlos, keine GPU nötig
- Ein einziger Schlüssel für Text, Bild und Video
- Asynchrone Aufgaben, Polling alle ~30 s (max 15 min)
- Prompts auf Deutsch und vielen weiteren Sprachen
- Auflösung, Frames und Dauer wählbar (bis 720p)
- 15 Anfragen/Minute mit automatischem Backoff

## Schnellstart-Beispiel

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

## Fazit

Die Agnes-API verwandelt jede App in einen kostenlosen Text-zu-Video-Generator. GET /v1/models ansehen, /v1/videos POSTen, Status pollieren. Mit den Hinweisen zu Limits oben starten Sie schnell.

## Official Resources

- Official page: https://video.lichuanyang.top/de/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top