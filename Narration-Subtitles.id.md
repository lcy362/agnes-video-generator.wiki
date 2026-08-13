> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fa)

# Narasi & Subtitle: Menambahkan Suara pada Video AI

Mode pembicara menyediakan suara TTS dan sinkronisasi bibir bawaan; teks-ke-video biasa mengharuskan Anda menambahkan narasi dan subtitle sendiri.

Pertanyaan umum saat baru memulai: apakah video buatan AI datang dengan narasi? Apakah saya harus menambahkan subtitle sendiri? Jawabannya bergantung pada mode generasi yang Anda gunakan. Mode pembicara menghasilkan suara dan sinkronisasi bibir secara otomatis di dalam model. Sedangkan teks-ke-video biasa hanya menghasilkan visual — tanpa narasi, tanpa subtitle. Panduan ini menjelaskan kedua kasus tersebut dan di mana menambahkan subtitle.

> 📖 **Official page:** [Narasi & Subtitle: Menambahkan Suara pada Video AI](https://video.lichuanyang.top/id/guides/narration-subtitles)
> 🔗 **原文链接：** https://video.lichuanyang.top/id/guides/narration-subtitles

## Mode pembicara: satu gambar referensi cukup untuk video presenter bersuara

Mode pembicara hanya membutuhkan satu gambar referensi digital human untuk menghasilkan video satu orang berbicara. Narasi dibuat otomatis oleh TTS bawaan, dan sinkronisasi bibir ditangani di dalam model — tanpa perlu merekam suara tambahan atau menyesuaikan secara manual. Catatan: adegan multi-karakter dan pustaka gerakan lanjutan tersedia di platform eksternal seperti HeyGen, Synthesia atau D-ID, dan tidak termasuk dalam mode pembicara di sini.

> 💡 Kiat: satu gambar presenter ditambah TTS bawaan sudah cukup — tidak perlu alat suara tambahan.

## Teks-ke-video biasa: tanpa narasi secara default

Jika Anda hanya mengubah prompt teks menjadi video dan tidak ada orang yang berbicara di dalam bingkai, hasilnya tidak memuat suara otomatis maupun subtitle. Anda hanya mendapatkan visual bersih, dan narasi serta subtitle ditangani sendiri di alat penyunting. Perhatikan juga batas generasi: hingga 15–20 detik per klip, resolusi 720p, dan batas kecepatan 16 permintaan per menit.

## Bagaimana cara menambahkan subtitle?

Klip teks-ke-video biasa tidak memiliki subtitle: bakar subtitle setelah ekspor menggunakan editor seperti CapCut, Premiere, atau sejenisnya. Jika ingin subtitle bawaan, ganti ke mode pembicara — video dari mode ini disertai subtitle yang tersinkronisasi dengan narasi.

## Coba di demo

Demo dan Studio daring sama-sama menyediakan pintu masuk mode pembicara, dan /api-docs membuka API lengkap. Buat video presenter bersuara dari satu gambar sekarang.

- [Coba Demo](https://video.lichuanyang.top/id/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/id/guides/narration-subtitles
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top