> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fa)

# API de vídeo: uma f PDF gratuita dele (geração de vídeo e imagens)

Use duas linhas de solicitação para converter o texto em um vídeo: enviar uma tarefa → pesquisar o status → recuperar o vídeo. Grátis, sem placa gráfica e amigável para desenvolvedores.

Agnes Open API (URL Base é https: / /apihub.agnes-ai.com), que fornece uma interface de programação para modelos de vídeo e imagem gratuitos. O uso típico é: primeiro postar para criar uma tarefa, depois pesquisar o status até ser concluído e, finalmente, baixar o filme do video_url retornado. Todo o processo é certificado pelo portador, com limite de velocidade de 16 vezes por minuto. Se atingir o 429, o índice recuará automaticamente e tentará novamente.

> 📖 **Official page:** [API de vídeo: uma f PDF gratuita dele (geração de vídeo e imagens)](https://video.lichuanyang.top/pt/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/pt/api-docs

## Endpoints da API

| Method | Endpoint | Descrição |
| --- | --- | --- |
| POST | /v1/videos | Cria uma Página vídeo (body: model, prompt, width/height, num_frames, frame_rate). |
| GET | /agnesapi | Consulta o estado via video_id, retornando status, progress e video_url. |
| POST | /v1/images/generations | Inicia uma geração de imagem com o modelo agnes-image-2.5-flash. |
| GET | /v1/models | Lista os modelos disponíveis de texto, image e vídeo com seus IDs. |

## Recursos da API

- 100% gratuito, sem GPU necessária
- Uma única chave para texto, imagens e vídeo
- Tarefas assíncronas verificadas a cada 30 s (máx 15 min)
- Estímulo em português e outras linguages
- Tamanho, frames e duração selecionáveis (até 720p)
- 15 requisições/min com backoff automático

## Exemplo de início rápido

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

## Conclusão

A API da Agnes permite plugar generatoção de vídeo de graça em qualquer aplicativo: veja /v1/models, envie um POST em /v1/videos e pause o estado. Aproveite o limite agar vencido ser rápido.

## Official Resources

- Official page: https://video.lichuanyang.top/pt/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top