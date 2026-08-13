> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fa)

> ⚠️ **Halaman ini telah berpindah. Laman rasmi kini menyediakan kandungan ini di:** [Panduan API Model Agnes](https://video.lichuanyang.top/ms/api-docs)。对应 wiki 页面：[[API-Docs.ms]]。
> 🔗 **New official page:** https://video.lichuanyang.top/ms/api-docs

# Panduan API Model Agnes

Tanpa alat pihak ketiga——panggil model video Agnes terus melalui HTTP, dengan contoh kod Python lengkap

## Prasyarat

Sebelum memanggil API, anda perlukan:

- Kunci API Agnes yang sah (dapatkan dari Agnes Cloud Platform)
- Pengetahuan asas permintaan HTTP (contoh Python disediakan, sebarang bahasa boleh digunakan)

## Endpoint API

Pengesahan — Semua permintaan API memerlukan pengesahan Bearer Token dalam pengepala:

## Badan Permintaan

Hantar permintaan POST dengan parameter JSON berikut:

| Parameter | Jenis | Wajib | Penerangan |
| --- | --- | --- | --- |
| string | string | Ya | Teks penerangan video (Inggeris atau Cina), disyorkan 20-200 aksara |
| number | string | Tidak | Tempoh video dalam saat, lalai 5, julat 3-30 |
| string | string | Tidak | Resolusi: 720p / 1080p, lalai 1080p |
| string | string | Tidak | Gaya video: cinematic / anime / realistic / abstract |
| boolean | string | Tidak | Jana narasi AI, lalai false |
| string | string | Tidak | Bahasa narasi: zh / en / ja / ko dll., memerlukan narration=true |
| boolean | string | Tidak | Jana sari kata, lalai false |

## Contoh Python Lengkap

Contoh Python lengkap——hantar tugas, tinjau status, dapatkan video:

Tidak mahu menulis kod? — Semua panggilan API di atas——pengesahan, pemasangan parameter, tinjauan status, cuba semula ralat——telah dikendalikan oleh Agnes Video Generator. Hanya buka pelayar anda, taip idea anda, dan jana video dengan satu klik. Ia adalah cara paling mudah untuk menggunakan model video Agnes.

## Official Resources

- Official page: https://video.lichuanyang.top/ms/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top