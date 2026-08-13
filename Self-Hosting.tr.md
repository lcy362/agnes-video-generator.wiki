> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fa)

# Kendi Kendine Barındırma Rehberi — AI Video Oluşturucuyu 4 Yolla Ücretsiz Çalıştırın

Agnes Video Generator'ı kendi bilgisayarınızda veya sunucunuzda çalıştırın: manuel, Docker, npm veya AI Agent — herhangi birini seçin, tamamen ücretsiz, GPU gerektirmez.

> 📖 **Official page:** [Kendi Kendine Barındırma Rehberi — AI Video Oluşturucuyu 4 Yolla Ücretsiz Çalıştırın](https://video.lichuanyang.top/tr/guides/self-hosting)
> 🔗 **原文链接：** https://video.lichuanyang.top/tr/guides/self-hosting

## Ortam Gereksinimleri

Dağıtımdan önce makinenizin şu gereksinimleri karşıladığından emin olun (Docker'ı seçerseniz bu adımı atlayın — imaj her şeyi içerir):

- Python 3.10+ (manuel ve npm yöntemleri için gerekli)
- ffmpeg (yalnızca manuel yöntem; Docker ve npm içinde barındırır)
- Node.js 18+ (yalnızca npm yöntemi)
- Git (depoyu klonlamak için)
- GPU yok, büyük RAM gerekmez — tüm AI hesaplamaları bulutta gerçekleşir, sıradan bir dizüstü bilgisayar yeterlidir

## Dört Dağıtım Yöntemi

Herhangi birini seçin, servis başlar; tarayıcınızda http://localhost:8765 adresini açın.

### Yöntem A: Manuel dağıtım (start.sh)

En geleneksel yöntem — neler olduğunu her adımda görmek istiyorsanız harika.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
./start.sh
```

Komut dosyası otomatik olarak sanal bir ortam oluşturur, bağımlılıkları kurar ve tarayıcıyı açar. Manuel başlatma: python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python server.py

### Yöntem B: Docker dağıtımı

Python veya ffmpeg kurulumu gerekmez — tek komutla başlar; imajlar linux/amd64 ve linux/arm64 için hem GHCR hem Docker Hub'a yayınlanır.

```bash
docker run -d -p 8765:8765 \
  -e AGNES_API_KEY=<your-api-key> \
  -v ~/agnes-data/working:/app/.working_dir \
  -v ~/agnes-data/config:/app/.agnes_config \
  ghcr.io/lcy362/free-short-video:latest
```

Docker Hub kullanıcıları: imaj adını lcy362/free-short-video:latest ile değiştirin. İki veri dizinini de bağladığınızdan emin olun, aksi halde kapsayıcı yeniden oluşturulduğunda videolarınız ve ayarlarınız kaybolur. PowerShell'de \ satır devam karakterlerini backtick ` ile değiştirin.

### Yöntem C: npm dağıtımı (CLI)

Tek komut tüm servisi başlatır — klonlama yok, manuel ortam kurulumu yok, ffmpeg otomatik olarak dahil edilir.

```bash
npx free-short-video
# Veya global kurun ve çalıştırın: free-short-video (kısa takma ad: fsv)
AGNES_API_KEY=<your-api-key> npx free-short-video
```

Seçenekler: --port <n> bağlantı noktasını değiştirir, --host 0.0.0.0 LAN erişimi içindir, --no-open tarayıcının otomatik açılmasını atlar. İlk çalıştırma otomatik olarak sanal bir ortam oluşturur ve bağımlılıkları kurar.

### Yöntem D: AI Agent destekli dağıtım

Proje AI kodlama asistanları için tasarlanmıştır — dağıtımı bir Agent'ın sizin için halletmesine izin verin.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
# Ardından AI ajanınıza söyleyin:
"Bu projenin AGENTS.md dosyasını oku, bağımlılıkları kur, API anahtarını yapılandır ve servisi başlat."
```

Proje, Agent'ın üzerinden geçip raporladığı dört katmanlı doğrulama kontrol listesi içeren bir AGENTS.md dağıtım rehberiyle gelir.

## Dağıtım Nasıl Doğrulanır

- Tarayıcı açılır (veya ziyaret edersiniz) http://localhost:8765 — Agnes Video Generator arayüzünü görmek başarı demektir
- Sayfanın üst kısmına ücretsiz API key'inizi yapıştırın ve oluşturmaya başlayın
- Süre referansı: basit video ≈ 1-3 dk, yaratıcı uzun video (5 sahne) ≈ 10-20 dk

## Kullanım İpuçları

- Devam ettirme: kesinti sonrası servisi yeniden başlatın ve görev listesindeki tamamlanmamış görevde 'Devam Et'e tıklayın
- Çıktı dizini: tüm ürünler .working_dir/{timestamp}_{task_id}/ içinde yaşar; final_video.mp4 final videodur (seslendirme ve altyazı ile)
- Port meşgul: 8765 portu doluysa macOS/Linux'ta lsof -ti:8765 | xargs kill çalıştırın; Windows'ta PID'yi bulmak için netstat -ano | findstr :8765, ardından taskkill kullanın
- Dakikada 16 API çağrısı hız sınırı vardır — servisi ücretsiz tutar; bilgisayarınızın yavaş olmasıyla ilgisi yoktur

## Kurmak istemiyor musunuz?

Resmî web sitesini açın ve çevrimiçi ücretsiz deneyin — kurulum gerekmez.

[Çevrimiçi dene →](https://video.lichuanyang.top)

## Official Resources

- Official page: https://video.lichuanyang.top/tr/guides/self-hosting
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top