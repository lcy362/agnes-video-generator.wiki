> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fa)

# Cara Menulis Prompt untuk Lima Mode

Teks-ke-video, video panjang kreatif, video naskah, video puisi, dan presenter digital — cara menulis tiap mode

Sebelum menulis prompt, pikirkan dulu mode mana yang mau kamu pakai: text-to-video (deskripsi satu klip, bisa lampirkan gambar referensi untuk mengunci subjek), video panjang kreatif (garis cerita + daftar adegan), video naskah (naskah penuh otomatis dipecah), video puisi (pecah kalimat demi kalimat puisi asli hasilkan visual) atau penyiar digital (gambar referensi + naskah narasi, suara dan subtitle otomatis dibuat, lihat 「Narasi dan Subtitle」). Lima mode ini fokus penulisannya beda-beda, kami jelaskan satu per satu di bawah. Semua mode tunduk pada batas yang sama: sekitar 16 request/menit, maksimal 720p, satu adegan paling lama 20 detik.

> 📖 **Official page:** [Cara Menulis Prompt untuk Lima Mode](https://video.lichuanyang.top/id/guides/prompt-tips)
> 🔗 **原文链接：** https://video.lichuanyang.top/id/guides/prompt-tips

## Lima mode, lima cara menulis

Tiap mode menekankan fokus yang berbeda.

| Mode | What to write | Try an example |
| --- | --- | --- |
| Teks-ke-video (satu paragraf) | Satu paragraf menjelaskan gambar langsung: subjek, aksi, latar, cahaya. Tulis seperti skrip sulih suara, kata yang bisa digambar. Untuk mengunci subjek, lampirkan gambar referensi (gambar-ke-video). | Contoh: teks ke video sederhana |
| Video panjang kreatif (multi-shot) | Beri alur cerita satu kalimat + daftar adegan per scene: waktu, tempat, tokoh, aksi, suasana. Model membuat tiap scene lalu menempelkannya. | Contoh: kreatif video panjang |
| Video naskah (panjang) | Tempelkan seluruh artikel atau naskah: AI membagi sesuai durasi baca, membuat visual per bagian, lalu menambahkan narasi dan subtitle terpadu sebelum dirangkai. Cocok untuk konten edukasi dan kursus. | Contoh: video naskah |
| Video puisi | Masukkan puisi, AI memecahnya baris demi baris: baris asli dibacakan dan disubtitle, visual dibuat sesuai makna tiap baris, lalu dirangkai menjadi film pendek berkesan. Cocok untuk puisi klasik dan animasi suasana. | Contoh: video puisi |
| Presenter digital | Foto referensi + naskah bicara. Wajah ditentukan gambar, nada ditentukan naskah; narasi & subtitle otomatis. Cocok untuk presentasi, edukasi, dan promosi. | Contoh: presenter digital |

## Tips umum menulis prompt

**Tulis secara konkret**

Ubah hal abstrak menjadi hal yang bisa digambar. Bukan «wanita cantik», tapi «wanita berbaju merah berput-put di peron yang dibungkus air hujan».

**Satu kalimat satu adegan**

Pisahkan adegan dengan titik dan titik koma; satu kalimat satu aksi. Jangan menjejalkan banyak hal dalam satu kalimat.

**Cahaya dan kamera itu penting**

Tuliskan arah cahaya, kontras, kedalaman, dan angle: cahaya hangat, shallow depth of field, handheld. Cahaya yang benar membuat kualitas langsung naik.

**Tentukan gaya di kalimat awal**

Buka dengan satu kalimat gaya: neon cyberpunk, gaya lukisan tinta. Gaya yang tetap membuat semua adegan serasi.

## Kesalahan umum

- **Satu prompt menumpuk adegan** — «ledakan+kejar+cinta» dalam satu kalimat — model memilih acak dan jadi kacau. Tulis satu adegan setiap kali.
- **Hanya kata sifat** — «Cantik, keren» adalah penilaian, bukan instruksi. Terjemahkan menjadi cahaya, komposisi, aksi, dan frame.
- **Lupa konsistensi subjek** — Wajah tokoh berubah tiap adegan karena subjek tidak dikunci. Beri gambar referensi atau ulangi ciri-cirinya.

## Coba di Demo

Tulis satu kalimat sesuai tips lalu tempel ke Demo, langsung jadi. Gratis.

- [Buka demo →](https://video.lichuanyang.top/id/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/id/guides/prompt-tips
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top