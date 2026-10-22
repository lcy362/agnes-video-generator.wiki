> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Biarkan Ejen AI Mengendalikan Projek Ini

Pasang satu kemahiran, kemudian cukup nyatakan hasil yang anda mahu

Kemahiran ini berdiri sendiri — ia memasang perkhidmatan, menghasilkan video dan menyiasat kegagalan sendiri; projek ini hanya enjin yang dipandunya. Anda tidak perlu clone repositori ini atau menghafal sebarang arahan.

> 📖 **Official page:** [Biarkan Ejen AI Mengendalikan Projek Ini](https://video.lichuanyang.top/ms/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/ms/guides/agent-skills

## Apa yang dilakukannya: satu gelung

- Pasang: periksa persekitaran, dapatkan persetujuan, letakkan perkhidmatan dalam `~/.agnes-video`, mulakan dan sahkan
- Cipta: pilih saluran paip, terima kunci API dengan selamat, hantar tugasan dan laporkan kemajuan
- Serah: salin fail ke direktori output dan laporkan laluan, tempoh dan resolusi
- Diagnosis: apabila gagal, kumpul bukti dan kelaskan sebagai konfigurasi, kapasiti hulu atau kecacatan sebenar
- Baiki: setelah anda bersetuju, betulkan kecacatan kecil, jalankan pra-semak dan buka PR

## Pemasangan: dua arahan

**Disyorkan: pasang dengan flint**

flint ialah pengurus kemahiran sumber terbuka yang mengutamakan setempat: daftarkan kemahiran ini sekali dan edarkannya ke mana-mana direktori ejen atau projek. Ia hanya membaca sumber setempat dan tidak pernah clone untuk anda, jadi sumber yang didaftarkan ialah direktori yang anda clone di atas. Percuma dan sumber terbuka; bintang dialu-alukan.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**Ejen memasang perkhidmatan sendiri**

Kemahiran memasang dan memulakan perkhidmatan mengikut keperluan, jadi tiada apa perlu di-clone dahulu. Persekitaran masa jalan, konfigurasi dan video siap kekal dalam satu akar data, dan larian seterusnya tidak memasang apa-apa.

**Atau: salin secara manual (tanpa flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

Kemahiran yang sama hanyalah direktori biasa: salin ke .agents/skills/ projek (mana-mana ejen yang membaca direktori itu boleh menggunakannya). Kosnya, anda ulang untuk setiap projek dan setiap ejen baharu.

## Selepas dipasang, minta hasil

- Tugasan saya gagal — cari puncanya dan beritahu sama ada wajar dibaiki.
- Video kreatif keluar tanpa bunyi. Saya mahu narasi dan sari kata — sediakan dan jalankan.
- Ambil tugasan saya yang selesai, perbaiki gesaan papan cerita, kemudian jana semula bahagian terjejas sahaja.

- [Repositori kemahiran](https://github.com/lcy362/agnes-video-generator-skills)
- [Panduan penuh (dokumen repositori)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## Di mana ejen paling membantu: Mod Manual

Mod Manual menjeda saluran paip pada titik semak: ejen membaca manifes artifak, menyunting fail di tempatnya, menunjukkan langkah hiliran yang akan dijalankan semula, kemudian meluluskan. "Perhalus narasi" menjadi satu permintaan.

- [Panduan Mod Manual](https://video.lichuanyang.top/ms/guides/manual-mode)

## Mula sekarang

Ejen tidak wajib: Studio web tidak perlu pemasangan, dan versi hos sendiri paling lengkap.

- [Panduan hos sendiri](https://video.lichuanyang.top/ms/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/ms/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/ms/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top