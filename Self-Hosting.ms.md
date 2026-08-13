> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fa)

# Panduan Hosting Sendiri — 4 Cara Percuma Menjalankan Penjana Video AI

Jalankan Agnes Video Generator pada komputer atau pelayan anda sendiri: manual, Docker, npm atau Ejen AI — pilih mana-mana satu, percuma sepenuhnya, tanpa GPU.

> 📖 **Official page:** [Panduan Hosting Sendiri — 4 Cara Percuma Menjalankan Penjana Video AI](https://video.lichuanyang.top/ms/guides/self-hosting)
> 🔗 **原文链接：** https://video.lichuanyang.top/ms/guides/self-hosting

## Keperluan Sistem

Semak keperluan ini sebelum penggunaan (boleh langkau dengan Docker — imej sudah merangkumi semua kebergantungan):

- Python 3.10+ (diperlukan untuk kaedah manual dan npm)
- ffmpeg (hanya kaedah manual; Docker dan npm menyertakannya)
- Node.js 18+ (hanya kaedah npm)
- Git (untuk mengklon repositori)
- Tiada GPU, tiada RAM besar diperlukan — semua pengiraan AI berlaku di awan, komputer riba biasa sudah memadai

## Empat Kaedah Penggunaan

Pilih mana-mana satu dan perkhidmatan bermula; buka http://localhost:8765 dalam pelayar.

### Kaedah A: penggunaan manual (start.sh)

Cara paling tradisional — sesuai jika anda mahu melihat setiap langkah yang berlaku.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
./start.sh
```

Skrip secara automatik mencipta persekitaran maya, memasang kebergantungan dan membuka pelayar. Permulaan manual: python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python server.py

### Kaedah B: penggunaan Docker

Tiada pemasangan Python atau ffmpeg diperlukan — satu arahan untuk bermula; imej diterbitkan ke GHCR dan Docker Hub (linux/amd64 dan linux/arm64).

```bash
docker run -d -p 8765:8765 \
  -e AGNES_API_KEY=<kunci-anda> \
  -v ~/agnes-data/working:/app/.working_dir \
  -v ~/agnes-data/config:/app/.agnes_config \
  ghcr.io/lcy362/free-short-video:latest
```

Pengguna Docker Hub: gantikan nama imej dengan lcy362/free-short-video:latest. Sentiasa lekapkan kedua-dua direktori data, jika tidak video dan tetapan anda akan hilang apabila kontena dicipta semula. Dalam PowerShell, gantikan \ baris bersambung dengan backtick `.

### Kaedah C: penggunaan npm (CLI)

Satu arahan memulakan keseluruhan perkhidmatan — tanpa klon, tanpa persediaan manual, ffmpeg disertakan automatik.

```bash
npx free-short-video
# Atau pasang secara global dan jalankan: free-short-video (alias pendek: fsv)
AGNES_API_KEY=<kunci-anda> npx free-short-video
```

Pilihan: --port <n> menukar port, --host 0.0.0.0 untuk akses LAN, --no-open supaya tidak membuka pelayar automatik. Larian pertama mencipta persekitaran maya dan memasang kebergantungan secara automatik.

### Kaedah D: penggunaan dibantu Ejen AI

Projek ini direka untuk pembantu pengaturcaraan AI — biarkan ejen menguruskan penggunaan.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
# Kemudian beritahu ejen AI anda:
"Baca AGENTS.md projek ini, pasang kebergantungan, konfigurasikan kunci API, dan mulakan perkhidmatan."
```

Projek disertakan panduan penggunaan AGENTS.md dengan senarai semak pengesahan empat lapisan yang dilaksanakan dan dilaporkan oleh ejen.

## Cara Mengesahkan Penggunaan

- Pelayar terbuka (atau anda melawat) http://localhost:8765 — melihat antara muka Agnes Video Generator bermakna berjaya
- Tampal kunci API percuma anda di bahagian atas halaman dan mula menjana
- Rujukan masa: video ringkas ≈ 1–3 min, video panjang kreatif (5 babak) ≈ 10–20 min

## Petua Penggunaan

- Sambung semula: selepas gangguan, mulakan semula perkhidmatan dan klik 'Sambung Semula' pada tugasan yang belum selesai dalam senarai
- Direktori output: semua fail berada dalam .working_dir/{timestamp}_{task_id}/; final_video.mp4 ialah video akhir (dengan narasi dan sari kata)
- Port sibuk: jika port 8765 digunakan, jalankan lsof -ti:8765 | xargs kill pada macOS/Linux; pada Windows gunakan netstat -ano | findstr :8765 untuk mencari PID kemudian taskkill
- Terdapat had 16 panggilan API seminit — ia wujud untuk memastikan perkhidmatan percuma; bukan komputer anda yang perlahan

## Tidak mahu memasang?

Buka laman web rasmi dan cuba dalam talian secara percuma — tanpa perlu memasang apa-apa.

[Cuba dalam talian →](https://video.lichuanyang.top)

## Official Resources

- Official page: https://video.lichuanyang.top/ms/guides/self-hosting
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top