> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Biarkan Ejen AI Mengendalikan Projek Ini

Daripada "ejen membaca projek" hingga "satu set kemahiran dalam semua ejen" — tiga peringkat

Projek ini menyertakan AGENTS.md yang ditulis untuk pembantu pengekodan AI: selepas membaca dokumen ini, ejen boleh memasang projek, menghasilkan video dan menyiasat kegagalan. Mahu melangkau langkah "belajar dahulu"? Pasang set kemahiran. Bertukar antara ejen? Ada peringkat ketiga.

> 📖 **Official page:** [Biarkan Ejen AI Mengendalikan Projek Ini](https://video.lichuanyang.top/ms/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/ms/guides/agent-skills

## Tiga peringkat akses

### 1. Peringkat 1: arahkan ejen ke repositori ini

Repositori ini menyertakan AGENTS.md dengan keperluan persekitaran, senarai semak pengesahan penggunaan empat lapisan dan konvensyen bersama (prefiks log, model cuba semula, peraturan i18n). Clone dahulu, kemudian berikan ayat di bawah kepada ejen anda.

> Baca AGENTS.md dalam projek ini, pasang kebergantungan, tetapkan kunci API, dan mulakan pelayan.

> Jalankan pemeriksaan pengesahan penggunaan.

Had: AGENTS.md berada dalam repositori, jadi ejen mesti boleh membacanya — dan ia merangkumi perubahan kod dan operasi.

### 2. Peringkat 2: pasang set kemahiran

Set kemahiran membungkus operasi harian menjadi tiga kemahiran siap pakai supaya ejen tidak perlu memahami projek dari awal. Ia hanya dokumentasi dan skrip kecil — tiada kod perkhidmatan, dan tiada kunci melaluinya.

**Tiga kemahiran**

- Penggunaan: gunakan, pilih mod, hantar dan pantau tugasan, sunting artifak pada titik semak mod manual
- Penyelesaian masalah: cari punca sebenar kegagalan dan sama ada wajar dibaiki
- Sumbangan: ubah kod dan luluskan PR melalui CI

**Disyorkan: pasang dengan flint**

flint ialah pengurus kemahiran sumber terbuka yang mengutamakan setempat: simpan kemahiran di satu tempat, daftar sekali dan sebarkan ke mana-mana direktori ejen atau projek. Ia hanya membaca sumber setempat dan tidak meng-clone untuk anda — sumber yang anda daftar ialah direktori yang di-clone di atas. Percuma dan sumber terbuka, Star amat dialu-alukan.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory
```

**Atau: salin secara manual (tanpa flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

Kemahiran yang sama hanyalah direktori biasa — salin ke .agents/skills/ projek (mana-mana ejen yang membaca direktori itu). Kosnya: ulang untuk setiap projek dan setiap ejen baharu.

**Selepas dipasang, minta hasil**

- Tugasan saya gagal — cari puncanya dan beritahu sama ada wajar dibaiki.
- Video kreatif keluar tanpa bunyi. Saya mahu narasi dan sari kata — sediakan dan jalankan.
- Ambil tugasan saya yang selesai, perbaiki gesaan papan cerita, kemudian jana semula bahagian terjejas sahaja.

- [Repositori kemahiran](https://github.com/lcy362/agnes-video-generator-skills)
- [Panduan penuh (dokumen repositori)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### 3. Peringkat 3: satu set kemahiran, semua ejen

Jika anda bertukar antara ejen, daftarkan repositori kemahiran dalam flint, pengurus kemahiran tempatan: ia memaut atau menyalin kemahiran ke setiap direktori ejen dan projek anda. Semuanya berjalan setempat — tanpa awan, akaun atau telemetri.

- [Flint](https://github.com/lcy362/flint)

## Di mana ejen paling membantu: Mod Manual

Mod Manual menjeda saluran paip pada titik semak: ejen membaca manifes artifak, menyunting fail di tempatnya, menunjukkan langkah hiliran yang akan dijalankan semula, kemudian meluluskan. "Perhalus narasi" menjadi satu permintaan.

- [Panduan Mod Manual](https://video.lichuanyang.top/ms/guides/manual-mode)

## Perbezaan ketiga-tiganya

- AGENTS.md — untuk mengubah kod projek ini
- Set kemahiran — untuk mengendalikan projek ini
- Halaman ini — ringkasan autoritatif yang dirujuk oleh laman web

## Mula sekarang

Ejen tidak wajib: Studio web tidak perlu pemasangan, dan versi hos sendiri paling lengkap.

- [Panduan hos sendiri](https://video.lichuanyang.top/ms/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/ms/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/ms/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top