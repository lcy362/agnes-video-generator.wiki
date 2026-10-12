> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fa)

# Panduan Mode Manual

Jeda di titik pemeriksaan untuk meninjau atau menyempurnakan artefak — auto untuk vibe, manual untuk output presisi.

Agnes Video Generator kini menawarkan Mode Manual: Mode Auto menjalankan seluruh pipeline dalam sekali jalan, cocok untuk «beri ide dan hasilkan secara vibe». Mode Manual menjeda di titik pemeriksaan yang dipilih, memungkinkan Anda mengonfirmasi, memodifikasi, atau meregenerasi artefak antara — ideal untuk karya dengan target yang jelas, dan Anda dapat menyerahkan artefak ke AI eksternal yang lebih kuat atau alat lain untuk meningkatkan hasil.

> 📖 **Official page:** [Panduan Mode Manual](https://video.lichuanyang.top/id/guides/manual-mode)
> 🔗 **原文链接：** https://video.lichuanyang.top/id/guides/manual-mode

## Mode Auto vs Mode Manual

Kedua mode memakai pipeline yang sama — perbedaannya hanya apakah Anda berhenti untuk memeriksa di tengah jalan:

### Mode Auto — vibe video generating

Masukkan ide dan seluruh pipeline berjalan dalam sekali jalan: storyboard → referensi → klip → narasi → subtitle → final, tanpa intervensi.

- Cocok untuk generasi vibe dari sebuah ide (vibe video generating)
- Nol kerja manual, output sekali klik
- Ada sedikit keacakan — bagus untuk eksplorasi ide

### Mode Manual — precise output

Jeda di titik pemeriksaan untuk mengonfirmasi atau menyempurnakan setiap artefak. Sesuaikan storyboard, poles narasi, perbaiki subtitle, sempurnakan klip — atau serahkan artefak ke AI eksternal yang lebih kuat dan masukkan kembali hasilnya.

- Cocok untuk ekspektasi keluaran yang jelas
- Setiap tahap dapat dipratinjau, dimodifikasi, atau diregenerasi
- Bekerja dengan AI eksternal yang lebih kuat / ffmpeg / PIL

## Di mana Mode Manual menjeda

Titik jeda berbeda menurut jenis tugas: video panjang kreatif (creative) mendukung titik pemeriksaan halus — setiap tahap yang menghasilkan artefak dapat dijeda; manuskrip, puisi, penyiar, dan jenis lain menggunakan titik standar. Centang titik yang diinginkan saat membuat tugas:

### Titik pemeriksaan halus (Video kreatif)

- **Analisis gambar image_analysis** — Menganalisis referensi dan gambar akhir
- **Cerita story** — Menghasilkan alur cerita
- **Naskah script** — Menghasilkan storyboard dan teks narasi
- **Referensi karakter character_ref** — Menghasilkan gambar referensi karakter
- **Prompt gambar akhir end_frame_prompts** — Menghasilkan prompt gambar akhir untuk setiap adegan
- **Gambar akhir end_frame_gen** — Membuat gambar akhir lebih dulu
- **Klip videos** — Pratinjau dan sempurnakan klip video setiap adegan
- **Narasi audio** — Dengarkan narasi; poles teks sebelum sintesis ulang jika perlu
- **Subtitle subtitle** — Periksa waktu dan pemisah baris
- **Final final** — Konfirmasi video akhir yang digabungkan

### Titik pemeriksaan standar (Manuskrip / Puisi / Penyiar)

- **Storyboard scenes** — Tinjau atau optimalkan skrip, deskripsi visual, dan teks narasi
- **Referensi references** — Periksa gambar referensi karakter (penyiar)
- **Klip videos** — Pratinjau dan sempurnakan klip video setiap adegan
- **Narasi audio** — Dengarkan narasi; poles teks sebelum sintesis ulang jika perlu
- **Subtitle subtitle** — Periksa waktu dan pemisah baris
- **Final final** — Konfirmasi video akhir yang digabungkan

## Empat cara memproses artefak

Saat jeda, pilih salah satu cara untuk memproses artefak saat ini:

- **🤖 AI ubah untuk saya** — Ketik permintaan perubahan (mis. «buat adegan 2 lebih sinematik»), model mengubah langsung, tinjau diff dan terapkan.
- **✏️ Saya edit sendiri** — Salin jalur artefak, edit secara lokal (JSON / subtitle / gambar / video), lalu klik «sudah diubah, lanjut».
- **🤝 Agen eksternal** — Salin prompt kolaborasi ke agen lokal yang lebih kuat (mis. TraeCode / CodeBuddy CLI), masukkan kembali hasilnya dan lanjut.
- **💻 Editor daring** — Edit artefak teks (naskah / narasi / subtitle) langsung di editor, bandingkan dengan aslinya kapan saja, simpan dan lanjut.

## Hanya langkah yang terdampak dijalankan ulang

Setelah modifikasi, sistem menjalankan ulang secara presisi melalui graf dependensi artefak: ubah narasi → hanya audio/subtitle/final; ubah deskripsi visual → hanya referensi/video/final. Artefak yang tidak terdampak dipertahankan.

## Beralih kapan saja

Tugas otomatis beralih ke manual dalam satu klik (jeda di titik aman berikutnya); tugas manual yang dijeda dapat kembali ke auto (membersihkan titik jeda dan langsung berjalan hingga selesai).

## Cara memilih: auto atau manual?

Tidak ada satu jawaban benar — pilih yang cocok:

- Output cepat & eksplorasi ide → Mode Auto, generasi vibe
- Ekspektasi visual / gaya / suara yang jelas → Mode Manual, sesuaikan setiap artefak
- Hasil di atas standar model → Mode Manual + AI eksternal yang lebih kuat atau alat

## Titik jeda bawaan

Titik jeda bawaan diisi otomatis menurut jenis tugas saat membuat (dapat ditambah/dihapus; yang tidak dicentang lewat otomatis):

- Video kreatif: cerita, naskah, referensi karakter, klip, subtitle
- Manuskrip / Puisi: storyboard, klip, subtitle
- Penyiar: storyboard, klip

## Di mana mode manual tidak didukung

Jenis teks-ke-video sederhana (satu rekaman) dan gambar sederhana tidak mendukung mode manual (artefak hanya dicantumkan setelah selesai).

## Gunakan semula Skills Anda

Semakin sering Anda bekerja di Mode Manual, semakin berulang prompt, skrip, dan alur kerja Anda. Kemas semuanya menjadi Skills yang dapat digunakan ulang agar proses dan kebiasaan Anda terbawa ke agen atau alat AI mana pun.

Flint — pengelola Skills AI sumber terbuka yang berorientasi lokal oleh penulis yang sama — memusatkan, menandai, menghapus duplikat, dan menerapkan Skills Anda ke direktori agen atau proyek mana pun melalui symlink/salinan. File Anda, aset Anda — tidak pernah terkunci.

- [Jelajahi Flint di GitHub](https://github.com/lcy362/flint)

## Mulai berkarya

Demo online memakai Mode Auto; Mode Manual adalah fitur desktop — unduh dan pilih «Manual» saat membuat tugas untuk merasakan jeda titik pemeriksaan.

- [Buka demo online](https://video.lichuanyang.top/id/demo)
- [Unduh versi desktop](https://github.com/lcy362/agnes-video-generator)

## Official Resources

- Official page: https://video.lichuanyang.top/id/guides/manual-mode
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top