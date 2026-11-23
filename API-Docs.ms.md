> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fa)

# API video: API percuma penjana video & imej AI

Dengan dua baris permintaan ubah teks menjadi video: hantar tugas → undi status → ambil video. Percuma, tak perlu GPU, mesra pembangun.

API terbuka Agnes (Base URL ialah https://apihub.agnes-ai.com) menyediakan antara muka pengaturcaraan untuk model video dan gambar percuma. Kegunaan biasa: dahulu POST bina satu tugas, kemudian undi status sehingga siap, akhir sekali muat turun hasil dari video_url yang dipulangkan. Sepanjang jalan pengesahan Bearer, had 16 permintaan seminit, kalau terkena 429 auto laksana eksponen backoff dan cuba semula.

> 📖 **Official page:** [API video: API percuma penjana video & imej AI](https://video.lichuanyang.top/ms/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/ms/api-docs

## Hujung API

| Method | Endpoint | Penerangan |
| --- | --- | --- |
| POST | /v1/videos | Mencipta tugas buku video. Body: model (agnes-video-2.5-flash), prompt, width/height, num_frames, frame_rate. Menggunakan id tugas. |
| GET | /agnesapi | Polling tugas oleh video_id; mengembalikan status (pending/completed/failed), progress dan video_url. |
| POST | /v1/images/generations | Mencipta tugas imej oleh model agnes-image-2.5-flash, prompt dan size. |
| GET | /v1/models | Senarai model teks, imej dan video serta model_id-nya. |

## Ciri API

- 100% percuma, tiada GPU diperlukan
- Satu kunci untuk teks, imej dan video
- Tugas asinkron dipolling setiap ~30 s (maks 15 min)
- Prompt dalam bahasa Melayu dan banyak bahasa lain
- Resolusi, bingkai dan durasi boleh dipilih (maks 720p)
- Had 15 permintaan/min dengan backoff automatik

## Contoh Mula Pantas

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

Agnes API membolehkan mana-mana pemaju memasang generasi video sebenar ke dalam aplikasi secara percuma. Lihat GET /v1/models, hantar POST /v1/videos dan polling hasilnya. Dengan had kerja di atas, anda boleh mula dengan cepat.

## Official Resources

- Official page: https://video.lichuanyang.top/ms/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top