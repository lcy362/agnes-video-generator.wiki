> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fa)

# API Video: API gratis untuk video & gambar AI

Dengan dua baris request ubah teks jadi video: kirim tugas → polling status → ambil video. Gratis, tidak perlu GPU, ramah developer.

Open API Agnes (Base URL-nya https://apihub.agnes-ai.com) menyediakan antarmuka pemrograman untuk model video dan gambar gratis. Pemakaian umum: dulu POST buat satu tugas, lalu polling status sampai selesai, terakhir download hasil dari video_url yang dikembalikan. Sepanjang jalan autentikasi Bearer, batas 16 request per menit, kalau kena 429 otomatis exponential backoff dan coba ulang.

> 📖 **Official page:** [API Video: API gratis untuk video & gambar AI](https://video.lichuanyang.top/id/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/id/api-docs

## Endpoint API

| Method | Endpoint | Deskripsi |
| --- | --- | --- |
| POST | /v1/videos | Membuat tugas video. Body: model (agnes-video-2.5-flash), prompt, width/height, num_frames, frame_rate. Mengembalikan id tugas. |
| GET | /agnesapi | Polling tugas per video_id; mengembalikan status (pending/completed/failed), progress, dan video_url. |
| POST | /v1/images/generations | Membuat tugas gambar dengan model agnes-image-2.5-flash, prompt dan size. |
| GET | /v1/models | Daftar model teks, gambar, dan video beserta model_id-nya. |

## Fitur API

- Seratus persen gratis, tanpa GPU
- Satu kunci untuk teks, gambar dan video
- Tugas asinkron dipolling tiap ~30 detik (maks 15 menit)
- Prompt dalam bahasa Indonesia dan berbagai bahasa
- Resolusi, frame, dan durasi bisa dipilih (maks 720p)
- Batas 16 permintaan/menit dengan backoff otomatis

## Contoh Memulai Cepat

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

## Kesimpulan

Agnes API memungkinkan siapa saja menambahkan generative video beredar ke aplikasi secara gratis. Lihat GET /v1/models, kirim POST /v1/videos, lalu polling hasilnya. Dengan limitasi di atas Anda siap cepat meluncur.

## Official Resources

- Official page: https://video.lichuanyang.top/id/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top