> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fa)

# API de generación de vídeo: API gratuita de vídeo e imágenes

Utilice dos líneas de solicitud para convertir el texto en un video: enviar una tarea → sondear el estado → recuperar el video. Gratis, sin tarjeta gráfica y amigable para desarrolladores.

La API abierta de Agnes (la URL Base es https: / /apihub.agnes-ai.com) proporciona una interfaz de programación para modelos gratuitos de vídeo e imágenes. El uso típico es: primero cree una tarea POST, luego sondee el estado hasta que se complete y finalmente descargue la película desde la video_url devuelta. Todo el proceso está certificado por portador y el límite de velocidad es de 16 veces por minuto. Si choca con el 429, se retirará automáticamente exponencialmente e intentará nuevamente.

> 📖 **Official page:** [API de generación de vídeo: API gratuita de vídeo e imágenes](https://video.lichuanyang.top/es/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/es/api-docs

## Endpoints de la API

| Method | Endpoint | Descripción |
| --- | --- | --- |
| POST | /v1/videos | Crea una tarea de vídeo. Body: model (agnes-video-2.5-flash), prompt, width/height, num_frames, frame_rate. Devuelve un id de tarea. |
| GET | /agnesapi | Consulta una tarea por video_id; devuelve status (pending/completed/failed), progress y video_url al terminar. |
| POST | /v1/images/generations | Crea una tarea de imagen con el modelo agnes-image-2.5-flash, un prompt y un size. |
| GET | /v1/models | Lista los modelos disponibles (texto, imagen, vídeo) con sus ids. |

## Características de la API

- Gratuito por completo, sin necesidad de GPU
- Una única clave para texto, imagen y vídeo
- Tareas asíncronas consultadas cada ~30 s (hasta 15 min)
- Prompts en chino y muchos otros idiomas
- Resolución, fotogramas y duración seleccionables hasta 720p
- Límite de 16 peticiones/min con espera automática

## Ejemplo de inicio rápido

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

## Conclusión

Agnes API permite conectar generación real de vídeo a cualquier app de forma gratuita. Consulta GET /v1/models, envía un POST /v1/videos y consulta hasta obtener el clip. Con los límites anteriores basta para empezar rápido.

## Official Resources

- Official page: https://video.lichuanyang.top/es/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top