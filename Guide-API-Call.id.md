> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fa)

> ⚠️ **Halaman ini telah dipindahkan. Situs resmi kini menyajikan konten ini di:** [Panduan API Model Agnes](https://video.lichuanyang.top/id/api-docs)。对应 wiki 页面：[[API-Docs.id]]。
> 🔗 **New official page:** https://video.lichuanyang.top/id/api-docs

# Panduan API Model Agnes

Tanpa alat pihak ketiga——panggil model video Agnes langsung melalui HTTP, dengan contoh kode Python lengkap

## Prasyarat

Sebelum memanggil API, Anda memerlukan:

- Kunci API Agnes yang valid (dapatkan dari Agnes Cloud Platform)
- Pengetahuan dasar permintaan HTTP (contoh Python disediakan, bahasa apa pun bisa digunakan)

## Endpoint API

Autentikasi — Semua permintaan API memerlukan autentikasi Bearer Token di header:

## Badan Permintaan

Kirim permintaan POST dengan parameter JSON berikut:

| Parameter | Tipe | Wajib | Deskripsi |
| --- | --- | --- | --- |
| string | string | Ya | Teks deskripsi video (Inggris atau Mandarin), disarankan 20-200 karakter |
| number | string | Tidak | Durasi video dalam detik, default 5, rentang 3-30 |
| string | string | Tidak | Resolusi: 720p / 1080p, default 1080p |
| string | string | Tidak | Gaya video: cinematic / anime / realistic / abstract |
| boolean | string | Tidak | Hasilkan narasi AI, default false |
| string | string | Tidak | Bahasa narasi: zh / en / ja / ko dll., memerlukan narration=true |
| boolean | string | Tidak | Hasilkan subtitle, default false |

## Contoh Python Lengkap

Contoh Python lengkap——kirim tugas, polling status, dapatkan video:

Tidak ingin menulis kode? — Semua panggilan API di atas——autentikasi, penyusunan parameter, polling status, percobaan ulang kesalahan——telah ditangani oleh Agnes Video Generator. Cukup buka browser Anda, ketik ide Anda, dan hasilkan video dengan satu klik. Ini adalah cara termudah untuk menggunakan model video Agnes.

## Official Resources

- Official page: https://video.lichuanyang.top/id/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top