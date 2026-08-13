> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# Dapatkan Kunci API Agnes AI Secara Percuma — Panduan Lengkap

Semua keupayaan AI Agnes Video Generator dikuasakan oleh API Agnes percuma. Daftar dalam 3 minit, konfigurasikan dengan tiga cara, mula cipta video AI tanpa kos.

> 📖 **Official page:** [Dapatkan Kunci API Agnes AI Secara Percuma — Panduan Lengkap](https://video.lichuanyang.top/ms/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/ms/guides/api-key

## Cara Mendapatkan Kunci

1. **Buka halaman pendaftaran**

Pergi ke platform.agnes-ai.com dan daftar dengan e-mel anda — percuma sepenuhnya, tanpa kad kredit.
2. **Buka pengurusan kunci**

Selepas log masuk, cari "API Key" atau "Pengurusan Kunci" dalam konsol.
3. **Cipta dan salin kunci anda**

Klik cipta, kemudian salin kunci API anda — rentetan panjang huruf dan nombor. Simpan di tempat selamat.
4. **Mula gunakan secara percuma**

Tampal kunci dalam antara muka Web atau tetapkan sebagai pemboleh ubah persekitaran, dan mula menjana video percuma, tanpa had. (maksimum 16 permintaan API seminit)

## Tiga Cara Konfigurasi

Pilih mana-mana satu — pemula disyorkan bermula dengan kaedah 1.

### Kaedah 1: tampal dalam antara muka Web (disyorkan untuk pemula)

Selepas perkhidmatan bermula, buka http://localhost:8765, tampal kunci dalam kotak input di bahagian atas halaman dan simpan — berkuat kuasa serta-merta.


### Kaedah 2: pemboleh ubah persekitaran AGNES_API_KEY

Sesuai untuk Docker dan penggunaan pelayan — kunci tidak pernah muncul dalam antara muka.

```bash
export AGNES_API_KEY="your-api-key"
# Atau di hadapan arahan permulaan:
AGNES_API_KEY=your-api-key ./start.sh
```

### Kaedah 3: tetapkan melalui API

Setara dengan mengisi dalam antara muka Web — sesuai untuk konfigurasi skrip.

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## Cara Mengesahkan Kunci Berfungsi

- Simpan dan mula menjana — jika kunci salah, penjanaan mengembalikan ralat 401.
- Jangan salin ruang tambahan di sekeliling kunci; ruang terbiar memecahkan pengesahan.

## Di Mana Boleh Gunakan Kunci Ini

- Demo dalam talian laman rasmi (tanpa pemasangan — tampal kunci dan terus guna)
- Agnes Video Generator yang digunakan secara tempatan (lihat panduan hosting sendiri)
- Studio Web (susun babak dalam pelayar anda)
- Panggilan terus API Agnes (lihat dokumentasi API dan panduan panggilan)

## Selesai dalam 3 minit — mula mencipta sekarang

Setelah mendapat kunci, cara terpantas untuk mencuba ialah demo dalam talian rasmi — tiada perisian perlu dipasang.

[Buka demo dalam talian →](https://video.lichuanyang.top/ms/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/ms/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top