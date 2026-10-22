> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Biarkan Agen AI Mengoperasikan Proyek Ini

Pasang satu skill, lalu cukup sebutkan hasil yang Anda inginkan

Skill ini mandiri — ia memasang layanan, membuat video, dan menyelidiki kegagalan sendiri; proyek ini hanya mesin yang dijalankannya. Anda tidak perlu clone repositori ini atau menghafal perintah apa pun.

> 📖 **Official page:** [Biarkan Agen AI Mengoperasikan Proyek Ini](https://video.lichuanyang.top/id/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/id/guides/agent-skills

## Yang dilakukannya: satu siklus

- Pasang: periksa lingkungan, minta persetujuan, pasang layanan di `~/.agnes-video`, jalankan dan verifikasi
- Buat: pilih pipeline, terima kunci API dengan aman, kirim tugas dan laporkan kemajuan
- Antar: salin berkas ke direktori keluaran dan laporkan path, durasi, serta resolusi
- Diagnosis: saat gagal, kumpulkan bukti dan klasifikasikan sebagai konfigurasi, kapasitas upstream, atau cacat nyata
- Perbaiki: setelah Anda setuju, perbaiki cacat kecil, jalankan pra-periksa, dan buka PR

## Pemasangan: dua perintah

**Disarankan: pasang dengan flint**

flint adalah pengelola skill sumber terbuka yang mengutamakan lokal: daftarkan skill ini sekali dan sebarkan ke direktori agen atau proyek mana pun. Ia hanya membaca sumber lokal dan tidak pernah clone untuk Anda, jadi sumber yang didaftarkan adalah direktori yang Anda clone di atas. Gratis dan sumber terbuka; bintang sangat dihargai.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**Agen memasang layanan sendiri**

Skill memasang dan menjalankan layanan sesuai kebutuhan, jadi tidak ada yang perlu di-clone lebih dulu. Runtime, konfigurasi, dan video jadi tersimpan di satu akar data, dan proses berikutnya tidak memasang apa pun.

**Atau: salin manual (tanpa flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

Skill yang sama hanyalah direktori biasa: salin ke .agents/skills/ proyek (agen mana pun yang membaca direktori itu bisa memakainya). Konsekuensinya, Anda mengulanginya untuk setiap proyek dan setiap agen baru.

## Setelah terpasang, minta hasil

- Tugas saya gagal — cari penyebabnya dan beri tahu apakah layak diperbaiki.
- Video kreatif keluar tanpa suara. Saya ingin narasi dan subtitle — siapkan dan jalankan.
- Ambil tugas saya yang sudah selesai, perbaiki prompt storyboard, lalu buat ulang hanya bagian yang terdampak.

- [Repositori keterampilan](https://github.com/lcy362/agnes-video-generator-skills)
- [Panduan lengkap (dokumen repositori)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## Di mana agen paling membantu: Mode Manual

Mode Manual menjeda alur di titik pemeriksaan: agen membaca manifes artefak, menyunting berkas di tempatnya, menampilkan langkah hilir yang akan dijalankan ulang, lalu menyetujui. "Perhalus narasi" menjadi satu permintaan.

- [Panduan Mode Manual](https://video.lichuanyang.top/id/guides/manual-mode)

## Mulai sekarang

Agen tidak wajib: Studio web tanpa pemasangan, dan versi swa-hosting paling lengkap.

- [Panduan swa-hosting](https://video.lichuanyang.top/id/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/id/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/id/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top