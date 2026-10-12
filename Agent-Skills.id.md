> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Biarkan Agen AI Mengoperasikan Proyek Ini

Dari "agen membaca proyek" hingga "satu set keterampilan di semua agen" — tiga tingkat

Proyek ini menyertakan AGENTS.md yang ditulis untuk asisten koding AI: setelah membaca satu dokumen ini, agen dapat memasang proyek, membuat video, dan menelusuri penyebab kegagalan. Ingin melewati langkah "belajar dulu"? Pasang set keterampilan. Berpindah antar agen? Ada tingkat ketiga.

> 📖 **Official page:** [Biarkan Agen AI Mengoperasikan Proyek Ini](https://video.lichuanyang.top/id/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/id/guides/agent-skills

## Tiga tingkat akses

### 1. Tingkat 1: arahkan agen ke repositori ini

Repositori menyertakan AGENTS.md berisi kebutuhan lingkungan, daftar periksa verifikasi penerapan empat lapis, dan konvensi bersama (prefiks log, model percobaan ulang, aturan i18n). Clone dulu, lalu berikan kalimat di bawah ke agen Anda.

> Baca AGENTS.md di proyek ini, pasang dependensi, konfigurasikan kunci API, lalu jalankan server.

> Jalankan pemeriksaan verifikasi penerapan.

Batasan: AGENTS.md berada di repositori, jadi agen harus bisa membacanya — dan isinya mencakup perubahan kode sekaligus operasi.

### 2. Tingkat 2: pasang set keterampilan

Set keterampilan mengemas operasi harian menjadi tiga keterampilan siap pakai sehingga agen tidak perlu memahami proyek dari awal. Isinya hanya dokumentasi dan skrip kecil — tanpa kode layanan, dan tidak melewati kunci apa pun.

**Tiga keterampilan**

- Penggunaan: terapkan, pilih mode, kirim dan pantau tugas, sunting artefak di titik pemeriksaan mode manual
- Pemecahan masalah: temukan penyebab sebenarnya dan apakah layak diperbaiki
- Kontribusi: ubah kode dan loloskan PR melalui CI

**Disarankan: pasang dengan flint**

flint adalah pengelola keterampilan sumber terbuka yang mengutamakan lokal: simpan keterampilan di satu tempat, daftarkan sekali, lalu sebarkan ke direktori agen atau proyek mana pun. Ia hanya membaca sumber lokal dan tidak meng-clone untuk Anda — sumber yang didaftarkan adalah direktori yang di-clone di atas. Gratis dan sumber terbuka, Star sangat dihargai.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory
```

**Atau: salin manual (tanpa flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

Keterampilan yang sama hanyalah direktori biasa — salin ke .agents/skills/ proyek (agen apa pun yang membaca direktori itu). Konsekuensinya: diulang untuk setiap proyek dan setiap agen baru.

**Setelah terpasang, minta hasil**

- Tugas saya gagal — cari penyebabnya dan beri tahu apakah layak diperbaiki.
- Video kreatif keluar tanpa suara. Saya ingin narasi dan subtitle — siapkan dan jalankan.
- Ambil tugas saya yang sudah selesai, perbaiki prompt storyboard, lalu buat ulang hanya bagian yang terdampak.

- [Repositori keterampilan](https://github.com/lcy362/agnes-video-generator-skills)
- [Panduan lengkap (dokumen repositori)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### 3. Tingkat 3: satu set keterampilan untuk semua agen

Jika Anda berpindah antar agen, daftarkan repositori keterampilan di flint, pengelola keterampilan lokal: ia menautkan atau menyalin keterampilan ke setiap direktori agen dan proyek Anda. Semuanya berjalan lokal — tanpa cloud, akun, atau telemetri.

- [Flint](https://github.com/lcy362/flint)

## Di mana agen paling membantu: Mode Manual

Mode Manual menjeda alur di titik pemeriksaan: agen membaca manifes artefak, menyunting berkas di tempatnya, menampilkan langkah hilir yang akan dijalankan ulang, lalu menyetujui. "Perhalus narasi" menjadi satu permintaan.

- [Panduan Mode Manual](https://video.lichuanyang.top/id/guides/manual-mode)

## Perbedaan ketiganya

- AGENTS.md — untuk mengubah kode proyek ini
- Set keterampilan — untuk mengoperasikan proyek ini
- Halaman ini — ringkasan otoritatif yang dirujuk situs web

## Mulai sekarang

Agen tidak wajib: Studio web tanpa pemasangan, dan versi swa-hosting paling lengkap.

- [Panduan swa-hosting](https://video.lichuanyang.top/id/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/id/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/id/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top