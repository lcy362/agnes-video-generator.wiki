> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fa)

# API генерации видео: бесплатный API для видео и изображений

Превратите текст в видео с помощью двухстрочного запроса: отправить задание → опросить статус → получить видео. Бесплатно, без видеокарты, дружелюбно к разработчикам.

Открытый API Agnes (базовый URL-адрес: https://apihub.agnes-ai.com) обеспечивает интерфейс программирования для бесплатных моделей видео и изображений. Типичное использование: сначала POST создает задачу, затем опрашивает статус до завершения и, наконец, загружает фрагмент с возвращенного video_url. Полный процесс сертифицирован носителем, ограничение скорости 16 раз в минуту. Если вы достигнете 429, вы автоматически отступите экспоненциально и повторите попытку.

> 📖 **Official page:** [API генерации видео: бесплатный API для видео и изображений](https://video.lichuanyang.top/ru/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/ru/api-docs

## Эндпоинты API

| Method | Endpoint | Описание |
| --- | --- | --- |
| POST | /v1/videos | Создаёт видео-задачу. Тело: model (agnes-video-2.5-flash), prompt, width/height, num_frames, frame_rate. Возвращает id задачи. |
| GET | /agnesapi | Опрашивает задачу по video_id; возвращает status (pending/completed/failed), progress и video_url по завершении. |
| POST | /v1/images/generations | Создаёт задачу генерации изображения: model agnes-image-2.5-flash, prompt и size. |
| GET | /v1/models | Список доступных моделей (текст, изображения, видео) с их id. |

## Возможности API

- Полностью бесплатно, GPU не нужен
- Единый ключ для текстовых, видео- и изображений
- Асинхронные задачи с опросом каждые ~30 с (до 15 минут)
- Промпты на китайском и многих других языках
- Выбор разрешения, числа кадров и длительности до 720p
- Лимит 16 запросов/мин с автоматическим откатом

## Пример быстрого старта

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

## Заключение

Agnes API избавляет любой разработчик от бесплатно подключает реальную генерацию видео. Сначала GET /v1/models, затем POST /v1/videos и опрос до готовности. С учётом лимитов выше можно быстро запуститься.

## Official Resources

- Official page: https://video.lichuanyang.top/ru/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top