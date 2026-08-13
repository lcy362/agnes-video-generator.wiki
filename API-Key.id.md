> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# Dapatkan Kunci API Agnes AI Gratis — Panduan Lengkap

Semua kemampuan AI Agnes Video Generator didukung API Agnes gratis. Daftar dalam 3 menit, konfigurasi dengan tiga cara, mulai membuat video AI tanpa biaya.

> 📖 **Official page:** [Dapatkan Kunci API Agnes AI Gratis — Panduan Lengkap](https://video.lichuanyang.top/id/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/id/guides/api-key

## Cara Mendapatkan Kunci

1. **Buka halaman pendaftaran**

Kunjungi platform.agnes-ai.com dan daftar dengan email Anda — sepenuhnya gratis, tanpa kartu kredit.
2. **Buka pengelolaan kunci**

Setelah masuk, temukan "API Key" atau "Pengelolaan Kunci" di konsol.
3. **Buat dan salin kunci Anda**

Klik buat, lalu salin kunci API Anda — serangkaian panjang huruf dan angka. Simpan di tempat aman.
4. **Mulai gunakan secara gratis**

Tempel kunci di antarmuka Web atau setel sebagai variabel lingkungan, lalu mulai membuat video gratis, tanpa batas. (maks 16 request API/menit)

## Tiga Cara Konfigurasi

Pilih salah satu — pemula disarankan mulai dari metode 1.

### Metode 1: tempel di antarmuka Web (disarankan untuk pemula)

Setelah layanan berjalan, buka http://localhost:8765, tempel kunci di kotak input bagian atas halaman lalu simpan — langsung berlaku.


### Metode 2: variabel lingkungan AGNES_API_KEY

Cocok untuk Docker dan deployment server — kunci tidak pernah muncul di antarmuka.

```bash
export AGNES_API_KEY="your-api-key"
# Atau di depan perintah mulai:
AGNES_API_KEY=your-api-key ./start.sh
```

### Metode 3: setel melalui API

Setara dengan mengisi di antarmuka Web — praktis untuk konfigurasi via skrip.

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## Cara Memastikan Kunci Berfungsi

- Simpan lalu mulai membuat — jika kunci salah, pembuatan akan mengembalikan error 401.
- Jangan ikut menyalin spasi ekstra di sekitar kunci; satu spasi bisa memutus autentikasi.

## Di Mana Kunci Ini Bisa Dipakai

- Demo online situs resmi (tanpa instalasi — tempel kunci dan langsung pakai)
- Agnes Video Generator yang di-deploy lokal (lihat panduan self-hosting)
- Studio Web (susun adegan di browser Anda)
- Panggilan langsung API Agnes (lihat dokumentasi API dan panduan panggilan)

## Selesai dalam 3 menit — mulai berkarya

Setelah punya kunci, cara tercepat mencobanya adalah demo online resmi — tanpa perlu menginstal apa pun.

[Buka demo online →](https://video.lichuanyang.top/id/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/id/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top