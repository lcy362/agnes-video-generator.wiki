> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fa)

# API vidéo : API gratuite de génération vidéo et d'images

Utilisez deux lignes de requête pour convertir le texte en vidéo: soumettre une tâche → sonder le statut → récupérer la vidéo. Gratuit, sans carte graphique et convivial pour les développeurs.

Agnes Open API (l'URL de Base est https: / /apihub.agnes-ai.com) fournit une interface de programmation pour des modèles vidéo et images gratuits. L'utilisation typique est la suivante: créez d'abord une tâche POST, puis interrogez le statut jusqu'à ce qu'il soit terminé, et enfin téléchargez le film à partir de l'url video_renvoyée. Certification Bearer complète, la limite de vitesse est de 16 fois par minute. Si vous heurtez le 429, vous vous retirerez automatiquement exponentiellement et réessayerez.

> 📖 **Official page:** [API vidéo : API gratuite de génération vidéo et d'images](https://video.lichuanyang.top/fr/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/fr/api-docs

## Points de terminaison API

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | /v1/videos | Crée une tâche vidéo (body : model, prompt, width/height, num_frames, frame_rate). Renvoie l'id de la tâche. |
| GET | /agnesapi | Interroge une tâche via video_id ; renvoie status, progress et video_url. |
| POST | /v1/images/generations | Crée une tâche image avec le modèle agnes-image-2.5-flash, un prompt et un size. |
| GET | /v1/models | Liste les modèles texte/image/vidéo disponibles avec leurs model_id. |

## Fonctionnalités API

- Entièrement gratuit, sans GPU
- Une seule clé pour texte, image et vidéo
- Tâches asynchrones pollées ~30 s (jusqu'à 15 min)
- Prompts en français d'abord puis multi-langues
- Résolution, images et durée réglables (jusqu'en 720p)
- 15 requêtes/min avec backoff automatique

## Exemple de démarrage rapide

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

## Conclusion

L'API Agnes permet à n'importe quel développeur d'ajouter une génération vidéo réelle et gratuite. Consultez /v1/models, envoyez /videos, puis interrogez. Avec les limites ci-dessus, lancez-vous vite.

## Official Resources

- Official page: https://video.lichuanyang.top/fr/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top