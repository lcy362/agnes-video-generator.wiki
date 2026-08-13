> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fa)

# Panduan Self-Hosting — 4 Cara Gratis Menjalankan Generator Video AI

Jalankan Agnes Video Generator di komputer atau server Anda sendiri: manual, Docker, npm, atau Agen AI — pilih salah satu, sepenuhnya gratis, tanpa GPU.

> 📖 **Official page:** [Panduan Self-Hosting — 4 Cara Gratis Menjalankan Generator Video AI](https://video.lichuanyang.top/id/guides/self-hosting)
> 🔗 **原文链接：** https://video.lichuanyang.top/id/guides/self-hosting

## Persyaratan Sistem

Periksa persyaratan ini sebelum deployment (bisa dilewati dengan Docker — image sudah berisi semua dependensi):

- Python 3.10+ (diperlukan untuk metode manual dan npm)
- ffmpeg (hanya metode manual; Docker dan npm sudah menyertakannya)
- Node.js 18+ (hanya metode npm)
- Git (untuk mengkloning repositori)
- Tanpa GPU, tanpa RAM besar — semua komputasi AI terjadi di cloud, laptop biasa sudah cukup

## Empat Metode Deployment

Pilih salah satu dan layanan akan berjalan; buka http://localhost:8765 di browser Anda.

### Metode A: deployment manual (start.sh)

Cara paling tradisional — cocok jika Anda ingin melihat setiap langkah yang terjadi.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
./start.sh
```

Skrip otomatis membuat lingkungan virtual, menginstal dependensi, dan membuka browser. Mulai manual: python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python server.py

### Metode B: deployment Docker

Tanpa perlu menginstal Python atau ffmpeg — satu perintah untuk mulai; image dipublikasikan ke GHCR dan Docker Hub (linux/amd64 dan linux/arm64).

```bash
docker run -d -p 8765:8765 \
  -e AGNES_API_KEY=<kunci-anda> \
  -v ~/agnes-data/working:/app/.working_dir \
  -v ~/agnes-data/config:/app/.agnes_config \
  ghcr.io/lcy362/free-short-video:latest
```

Pengguna Docker Hub: ganti nama image dengan lcy362/free-short-video:latest. Selalu mount kedua direktori data, jika tidak video dan pengaturan Anda akan hilang saat container dibuat ulang. Di PowerShell, ganti \ kelanjutan baris dengan backtick `.

### Metode C: deployment npm (CLI)

Satu perintah memulai seluruh layanan — tanpa kloning, tanpa pengaturan manual, ffmpeg otomatis disertakan.

```bash
npx free-short-video
# Atau instal global lalu jalankan: free-short-video (alias singkat: fsv)
AGNES_API_KEY=<kunci-anda> npx free-short-video
```

Opsi: --port <n> untuk mengganti port, --host 0.0.0.0 untuk akses LAN, --no-open agar tidak membuka browser otomatis. Peluncuran pertama otomatis membuat lingkungan virtual dan menginstal dependensi.

### Metode D: deployment berbantuan Agen AI

Proyek ini dirancang untuk asisten pemrograman AI — biarkan agen menangani deployment.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
# Lalu katakan pada agen AI Anda:
"Baca AGENTS.md proyek ini, instal dependensi, konfigurasikan kunci API, lalu mulai layanannya."
```

Proyek dilengkapi panduan deployment AGENTS.md dengan daftar periksa verifikasi empat lapis yang dijalankan dan dilaporkan oleh agen.

## Cara Memastikan Deployment Berhasil

- Browser terbuka (atau Anda membuka) http://localhost:8765 — melihat antarmuka Agnes Video Generator berarti sukses
- Tempel kunci API gratis Anda di bagian atas halaman dan mulailah membuat
- Referensi waktu: video sederhana ≈ 1–3 menit, video panjang kreatif (5 adegan) ≈ 10–20 menit

## Tips Penggunaan

- Lanjutkan: setelah terputus, mulai ulang layanan dan klik 'Lanjutkan' pada tugas yang belum selesai di daftar tugas
- Direktori output: semua file berada di .working_dir/{timestamp}_{task_id}/; final_video.mp4 adalah video akhir (dengan narasi dan subtitle)
- Port sibuk: jika port 8765 terpakai, jalankan lsof -ti:8765 | xargs kill di macOS/Linux; di Windows gunakan netstat -ano | findstr :8765 untuk mencari PID lalu taskkill
- Ada batas 16 panggilan API per menit — itu ada agar layanan tetap gratis; bukan komputer Anda yang lambat

## Tidak mau menginstal?

Buka situs web resmi dan coba secara online gratis — tanpa perlu instalasi apa pun.

[Coba online →](https://video.lichuanyang.top)

## Official Resources

- Official page: https://video.lichuanyang.top/id/guides/self-hosting
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top