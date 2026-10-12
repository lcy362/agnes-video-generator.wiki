> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fa)

# Token percuma: dua cara mendapat API model teks tanpa bayaran

Sambungkan model percuma AMD Radeon Cloud dan OpenRouter ke pembekal teks Agnes Video Generator dan jalankan penulisan skrip AI serta prompt tanpa kos

Sejak v7.0.0, lapisan penjanaan teks Agnes Video Generator menerima pembekal pihak ketiga. Penulisan skrip AI, prompt babak, pemisahan puisi, segmentasi manuskrip dan penulisan semula prompt imej tidak lagi perlu berjalan pada model Agnes terbina dalam — ia boleh berjalan pada model percuma yang anda konfigurasi sendiri. Dua pilihan yang berbaloi sekarang: API model percuma Radeon Cloud rasmi AMD, dan model percuma OpenRouter yang ID berakhir dengan `:free`.

> 📖 **Official page:** [Token percuma: dua cara mendapat API model teks tanpa bayaran](https://video.lichuanyang.top/ms/guides/free-tokens)
> 🔗 **原文链接：** https://video.lichuanyang.top/ms/guides/free-tokens

## Dua pilihan percuma

### AMD Radeon Cloud — API model percuma rasmi AMD

Untuk model teks kami syorkan AMD Radeon Cloud — API model percuma rasmi AMD. Model percuma daripada pembekal lain juga disokong (model berbayar pun boleh, tetapi tidak perlu).

- Cara dapatkan kunci: log masuk ke Token Factory dan buka Public Free Model APIs (nombor telefon, e-mel atau log masuk GitHub sudah cukup — tiada kad kredit diperlukan).
- Pilih protokol serasi OpenAI dan gunakan Base URL di bawah.
- Titik akhir kongsi percuma menawarkan beberapa model utama (contohnya DeepSeek-V4-Flash, Qwen3.8-Flash-Next, MiniCPM5-1B); satu kunci berfungsi untuk semuanya — semak senarai sebenar pada halaman tersebut.
- Nota: titik akhir kongsi dihadkan mengikut kunci dan IP serta ada had harian; ia sesuai untuk nyahpepijat dan tugasan teks ringan, bukan API pengeluaran berkeupayaan tinggi.

**Base URL (protokol serasi OpenAI)**: `https://developer.amd.com.cn/radeon/api/v1`

- [Dapatkan kunci dari Token Factory](https://developer.amd.com.cn/radeon/modelapis)

### OpenRouter — Get laluan agregasi model percuma

OpenRouter menggabungkan model daripada banyak vendor di sebalik satu titik akhir serasi OpenAI, dan banyak daripadanya mempunyai varian percuma: jika ID model berakhir dengan `:free` ia boleh dipanggil secara percuma, dan satu kunci berfungsi untuk semua model. Berguna apabila anda mahu banyak model sekali gus atau mahu membandingkan gaya penulisan mereka.

- Cara dapatkan kunci: daftar di OpenRouter (log masuk Google atau GitHub sudah memadai), kemudian cipta API key pada halaman Keys — tiada kad kredit diperlukan.
- Contoh model percuma: `z-ai/glm-5.2:free`, `qwen/qwen3.8-27b:free`, `google/gemma-4-31b-it:free`, `nvidia/nemotron-3-super-120b-a12b:free` dan banyak lagi; senarai berubah dari semasa ke semasa, jadi semak senarai model percuma rasmi.
- Had kadar: varian percuma mempunyai had permintaan seminit dan sehari, berperingkat mengikut jumlah kredit yang dibeli oleh akaun anda, dan akaun atau kunci tambahan tidak dapat memintasnya; pembekal huluan juga boleh memulangkan 429, dan cuba semula sudah memadai.
- Cara guna: protokolnya serasi OpenAI, Base URL di bawah, dan anda hanya perlu masukkan id model (dengan akhiran `:free`) ke dalam senarai model pembekal.

**Base URL (protokol serasi OpenAI)**: `https://openrouter.ai/api/v1`

- [Cipta kunci di OpenRouter](https://openrouter.ai/keys)

## Menyambung pada versi hos kendiri

1. 1. Dapatkan kunci percuma daripada AMD atau OpenRouter.
2. 2. Sebarkan versi hos kendiri 7.0.0 atau lebih baharu (Studio web masih menggunakan model teks Agnes terbina dalam dan belum membuka pembekal pihak ketiga).
3. 3. Buka Web UI setempat (lalai http://localhost:8765), pergi ke Pengurusan Pembekal dalam tetapan dan klik Tambah pembekal.
4. 4. Pilih protokol serasi OpenAI, tampal Base URL yang sepadan dan kunci anda, kemudian guna Dapatkan atau taip id model; simpan dan tukar model teks kepada model pembekal tersebut.

## Perkara untuk diingat

- Keupayaan ini kini hanya tersedia dalam versi hos kendiri (v7.0.0 dan ke atas): Studio web masih menggunakan model teks Agnes terbina dalam dan akan menyusul kemudian.
- Kuota percuma terhad dan boleh berubah bila-bila masa: cuba tugasan kecil dahulu, kemudian putuskan sama ada mahu bergantung padanya setiap hari.
- Kunci disimpan dalam instans hos kendiri anda (atau pelayar) sahaja dan tidak dimuat naik ke laman ini — tetapi jangan kongsi kunci secara terbuka.
- Model imej dan video belum ada alternatif percuma yang sesuai, jadi ia tidak boleh dikonfigurasi; jika anda tahu model yang bagus, buka GitHub Issue atau Discussion.

## Mula berkarya

Setelah model teks percuma dikonfigurasi, penulisan skrip AI, prompt babak dan prompt imej semuanya melalui pembekal anda sendiri, dan penjanaan video kekal percuma.

- [Buka Studio web](https://video.lichuanyang.top/ms/studio)
- [Panduan hos kendiri](https://video.lichuanyang.top/ms/guides/self-hosting)

## Official Resources

- Official page: https://video.lichuanyang.top/ms/guides/free-tokens
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top