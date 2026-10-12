> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fa)

# Panduan Mod Manual

Berhenti seketika di titik semakan untuk menyemak atau memperhalus artifak — auto untuk vibe, manual untuk output tepat.

Agnes Video Generator kini menawarkan Mod Manual: Mod Auto menjalankan keseluruhan saluran paip dalam satu laluan, sesuai untuk «beri idea dan jana mengikut vibe». Mod Manual berhenti seketika di titik semakan yang dipilih, membolehkan anda mengesahkan, mengubah atau menjana semula artifak perantaraan — sesuai untuk kerja dengan sasaran yang jelas, dan anda boleh menyerahkan artifak kepada AI luaran yang lebih kuat atau alat lain untuk meningkatkan hasil.

> 📖 **Official page:** [Panduan Mod Manual](https://video.lichuanyang.top/ms/guides/manual-mode)
> 🔗 **原文链接：** https://video.lichuanyang.top/ms/guides/manual-mode

## Mod Auto vs Mod Manual

Kedua-dua mod berkongsi saluran paip yang sama — bezanya hanya sama ada anda berhenti untuk menyemak di tengah jalan:

### Mod Auto — vibe video generating

Masukkan idea dan keseluruhan saluran paip berjalan dalam satu laluan: storyboard → rujukan → klip → suara latar → sari kata → akhir, tanpa campur tangan.

- Sesuai untuk penjanaan vibe daripada idea (vibe video generating)
- Sifar kerja manual, output satu klik
- Sedikit rawak dalam hasil — bagus untuk meneroka idea

### Mod Manual — precise output

Berhenti seketika di titik semakan untuk mengesahkan atau memperhalus setiap artifak. Laraskan storyboard, poles suara latar, betulkan sari kata, perhalus klip — atau serahkan artifak kepada AI luaran yang lebih kuat dan masukkan semula hasilnya.

- Sesuai untuk jangkaan output yang jelas
- Setiap peringkat boleh dipratonton, diubah atau dijana semula
- Berfungsi dengan AI luaran yang lebih kuat / ffmpeg / PIL

## Di mana Mod Manual berhenti

Titik henti berbeza mengikut jenis tugas: video panjang kreatif (creative) menyokong titik semakan halus — setiap peringkat yang menghasilkan artifak boleh berhenti; manuskrip, puisi, penyampai dan jenis lain menggunakan titik standard. Tandakan titik yang dikehendaki semasa mencipta tugas:

### Titik semakan halus (Video kreatif)

- **Analisis imej image_analysis** — Menganalisis rujukan dan imej akhir
- **Cerita story** — Menjana plot cerita
- **Skrip script** — Menjana skrip storyboard dan suara latar
- **Rujukan watak character_ref** — Menjana imej rujukan watak
- **Prompts imej akhir end_frame_prompts** — Menjana prompts imej akhir untuk setiap adegan
- **Imej akhir end_frame_gen** — Pratjana imej akhir
- **Klip video videos** — Pratonton dan perhalus klip video setiap adegan
- **Suara latar audio** — Dengar suara latar; poles teks sebelum sintesis semula jika perlu
- **Sari kata subtitle** — Semak masa dan pemisah baris
- **Akhir final** — Sahkan video akhir yang digabungkan

### Titik semakan standard (Manuskrip / Puisi / Penyampai)

- **Storyboard scenes** — Semak atau optimumkan skrip, penerangan visual dan teks suara latar
- **Rujukan references** — Periksa imej rujukan watak (penyampai)
- **Klip video videos** — Pratonton dan perhalus klip video setiap adegan
- **Suara latar audio** — Dengar suara latar; poles teks sebelum sintesis semula jika perlu
- **Sari kata subtitle** — Semak masa dan pemisah baris
- **Akhir final** — Sahkan video akhir yang digabungkan

## Empat cara memproses artifak

Apabila berhenti, pilih satu cara untuk memproses artifak semasa:

- **🤖 AI ubah untuk saya** — Taip permintaan perubahan (cth. «jadikan adegan 2 lebih sinematik»), model mengubah terus, semak diff dan terapkan.
- **✏️ Saya ubah sendiri** — Salin laluan artifak, ubah secara tempatan (JSON / sari kata / imej / video), kemudian klik «sudah diubah, teruskan».
- **🤝 Ejen luaran** — Salin gesaan kerjasama kepada ejen tempatan yang lebih kuat (cth. TraeCode / CodeBuddy CLI), masukkan semula hasil dan teruskan.
- **💻 Editor dalam talian** — Edit artifak teks (skrip / suara latar / sari kata) terus dalam editor, bandingkan dengan asal pada bila-bila masa, simpan dan teruskan.

## Hanya langkah yang terjejas dijalankan semula

Selepas pengubahsuaian, sistem menjalankan semula dengan tepat melalui graf kebergantungan artifak: ubah suara latar → hanya audio/sari kata/akhir; ubah penerangan visual → hanya rujukan/video/akhir. Artifak yang tidak terjejas dikekalkan.

## Tukar pada bila-bila masa

Tugas automatik bertukar ke manual dalam satu klik (berhenti di titik selamat seterusnya); tugas manual yang berhenti boleh kembali ke auto (membersihkan titik henti dan berjalan hingga siap serta-merta).

## Cara memilih: auto atau manual?

Tiada satu jawapan betul — pilih yang sesuai:

- Output pantas & meneroka idea → Mod Auto, penjanaan vibe
- Jangkaan visual / gaya / suara yang jelas → Mod Manual, haluskan setiap artifak
- Hasil melebihi lalai model → Mod Manual + AI luaran yang lebih kuat atau alat

## Titik henti lalai

Titik henti lalai diisi automatik mengikut jenis tugas semasa mencipta (boleh tambah/buang; yang tidak ditanda lalu secara automatik):

- Video kreatif: cerita, skrip, rujukan watak, klip, sari kata
- Manuskrip / Puisi: storyboard, klip, sari kata
- Penyampai: storyboard, klip

## Di mana mod manual tidak disokong

Jenis teks-ke-video ringkas (satu rakaman) dan imej ringkas tidak menyokong mod manual (artifak hanya disenaraikan selepas siap).

## Guna semula Skills anda

Semakin kerap bekerja dalam Mod Manual, semakin berulang prompt, skrip dan aliran kerja anda. Bungkus semuanya menjadi Skills yang boleh diguna semula supaya proses dan tabiat anda diwarisi oleh mana-mana agent atau alatan AI.

Flint — pengurus Skills AI sumber terbuka setempat oleh pengarang yang sama — memusatkan, menanda, menyahduplikasi dan menyebarkan Skills anda ke mana-mana direktori agent atau projek melalui symlink/salinan. Fail anda, aset anda — tidak pernah dikunci.

- [Terokai Flint di GitHub](https://github.com/lcy362/flint)

## Mula mencipta

Demo dalam talian menggunakan Mod Auto; Mod Manual ialah ciri desktop — muat turun dan pilih «Manual» semasa mencipta tugas untuk mengalami hentian titik semakan.

- [Buka demo dalam talian](https://video.lichuanyang.top/ms/demo)
- [Muat turun versi desktop](https://github.com/lcy362/agnes-video-generator)

## Official Resources

- Official page: https://video.lichuanyang.top/ms/guides/manual-mode
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top