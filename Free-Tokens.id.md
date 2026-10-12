> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fa)

# Token gratis: dua cara mendapatkan API model teks tanpa biaya

Sambungkan model gratis AMD Radeon Cloud dan OpenRouter ke penyedia teks Agnes Video Generator dan jalankan penulisan naskah AI serta prompt tanpa biaya

Sejak v7.0.0, lapisan pembuatan teks Agnes Video Generator menerima penyedia pihak ketiga. Penulisan naskah AI, prompt adegan, pemisahan puisi, segmentasi naskah, dan penulisan ulang prompt gambar tidak lagi harus berjalan di model Agnes bawaan — semuanya bisa berjalan di model gratis yang Anda konfigurasi sendiri. Dua opsi yang layak dipakai sekarang: API model gratis Radeon Cloud resmi AMD, dan model gratis OpenRouter yang ID-nya berakhiran `:free`.

> 📖 **Official page:** [Token gratis: dua cara mendapatkan API model teks tanpa biaya](https://video.lichuanyang.top/id/guides/free-tokens)
> 🔗 **原文链接：** https://video.lichuanyang.top/id/guides/free-tokens

## Dua opsi gratis

### AMD Radeon Cloud — API model gratis resmi AMD

Untuk model teks kami merekomendasikan AMD Radeon Cloud — API model gratis resmi AMD. Model gratis dari vendor lain juga didukung (model berbayar pun bisa, tapi tidak diperlukan).

- Cara mendapat key: masuk ke Token Factory dan buka Public Free Model APIs (nomor telepon, email, atau login GitHub sudah cukup — tanpa kartu kredit).
- Pilih protokol kompatibel OpenAI dan gunakan Base URL di bawah.
- Endpoint bersama gratis menyediakan beberapa model populer (misalnya DeepSeek-V4-Flash, Qwen3.8-Flash-Next, MiniCPM5-1B); satu key berlaku untuk semuanya — cek daftar sebenarnya di halaman tersebut.
- Catatan: endpoint bersama dibatasi per key dan per IP serta punya batas harian; cocok untuk debugging dan tugas teks ringan, bukan API produksi dengan konkurensi tinggi.

**Base URL (protokol kompatibel OpenAI)**: `https://developer.amd.com.cn/radeon/api/v1`

- [Dapatkan key dari Token Factory](https://developer.amd.com.cn/radeon/modelapis)

### OpenRouter — Gateway agregasi model gratis

OpenRouter menggabungkan model dari banyak vendor di balik satu endpoint kompatibel OpenAI, dan banyak di antaranya punya varian gratis: jika ID model berakhiran `:free` Anda bisa memanggilnya gratis, dan satu key berlaku untuk semua model. Praktis saat ingin banyak model sekaligus atau membandingkan gaya penulisannya.

- Cara mendapat key: daftar di OpenRouter (login Google atau GitHub cukup), lalu buat API key di halaman Keys — tanpa kartu kredit.
- Contoh model gratis: `z-ai/glm-5.2:free`, `qwen/qwen3.8-27b:free`, `google/gemma-4-31b-it:free`, `nvidia/nemotron-3-super-120b-a12b:free` dan lainnya; daftarnya berubah dari waktu ke waktu, jadi cek daftar model gratis resmi.
- Batas laju: varian gratis punya batas permintaan per menit dan per hari, yang tingkatnya ditentukan total kredit yang pernah dibeli akun Anda, dan akun atau key tambahan tidak bisa melewatinya; penyedia hulu juga bisa mengembalikan 429, dan cukup dicoba ulang.
- Cara pakai: protokolnya juga kompatibel OpenAI, Base URL di bawah, dan cukup masukkan id model (dengan akhiran `:free`) ke daftar model penyedia.

**Base URL (protokol kompatibel OpenAI)**: `https://openrouter.ai/api/v1`

- [Buat key di OpenRouter](https://openrouter.ai/keys)

## Menyambungkan di versi self-hosted

1. 1. Dapatkan key gratis dari AMD atau OpenRouter.
2. 2. Deploy versi self-hosted 7.0.0 atau lebih baru (Studio web masih memakai model teks Agnes bawaan dan belum membuka penyedia pihak ketiga).
3. 3. Buka Web UI lokal (default http://localhost:8765), masuk ke Pengelolaan Penyedia di pengaturan, lalu klik Tambah penyedia.
4. 4. Pilih protokol kompatibel OpenAI, tempel Base URL yang sesuai dan key Anda, lalu gunakan Ambil atau ketik id model; simpan dan ganti model teks ke model penyedia tersebut.

## Hal yang perlu diperhatikan

- Kemampuan ini saat ini hanya tersedia di versi self-hosted (v7.0.0 ke atas): Studio web masih memakai model teks Agnes bawaan dan akan menyusul pada rilis berikutnya.
- Kuota gratis terbatas dan bisa berubah kapan saja: coba tugas kecil dulu, baru putuskan apakah akan dipakai sehari-hari.
- Key hanya disimpan di instans self-hosted Anda (atau browser) dan tidak diunggah ke situs ini — tetapi jangan bagikan key secara publik.
- Model gambar dan video belum punya alternatif gratis yang cocok, jadi belum bisa dikonfigurasi; jika Anda tahu model yang bagus, buka GitHub Issue atau Discussion.

## Mulai berkarya

Setelah model teks gratis dikonfigurasi, penulisan naskah AI, prompt adegan, dan prompt gambar semuanya lewat penyedia Anda sendiri, dan pembuatan video tetap gratis.

- [Buka Studio web](https://video.lichuanyang.top/id/studio)
- [Panduan self-hosting](https://video.lichuanyang.top/id/guides/self-hosting)

## Official Resources

- Official page: https://video.lichuanyang.top/id/guides/free-tokens
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top