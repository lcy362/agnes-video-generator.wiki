> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# Ücretsiz Agnes AI API Key Alın — Eksiksiz Rehber

Agnes Video Generator'ın tüm AI yetenekleri ücretsiz Agnes API ile çalışır. 3 dakikada kayıt olun, üç şekilde yapılandırın, sıfır maliyetle AI video oluşturmaya başlayın.

> 📖 **Official page:** [Ücretsiz Agnes AI API Key Alın — Eksiksiz Rehber](https://video.lichuanyang.top/tr/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/tr/guides/api-key

## Key Nasıl Alınır

1. **Kayıt sayfasını açın**

platform.agnes-ai.com adresine gidin ve e-postanızla kayıt olun — tamamen ücretsiz, kredi kartı gerekmez.
2. **Anahtar yönetimini açın**

Giriş yaptıktan sonra konsolda "API Key" veya "Anahtar Yönetimi" bölümünü bulun.
3. **Key'inizi oluşturun ve kopyalayın**

Oluştur'a tıklayın, ardından API key'inizi kopyalayın — uzun bir harf ve rakam dizisi. Güvenli bir yerde saklayın.
4. **Ücretsiz kullanmaya başlayın**

Key'i Web arayüzüne yapıştırın veya ortam değişkeni olarak ayarlayın ve sınırsız, ücretsiz video oluşturmaya başlayın. (dakikada en fazla 16 API isteği)

## Üç Yapılandırma Yolu

Herhangi birini seçin — yeni başlayanlar 1. yöntemle başlamalı.

### Yöntem 1: Web arayüzüne yapıştırın (yeni başlayanlar için önerilir)

Servis başladıktan sonra http://localhost:8765 adresini açın, key'i sayfanın üstündeki giriş kutusuna yapıştırıp kaydedin — anında etkili olur.


### Yöntem 2: AGNES_API_KEY ortam değişkeni

Docker ve sunucu dağıtımları için en iyisi — key asla arayüze düşmez.

```bash
export AGNES_API_KEY="your-api-key"
# Veya başlatma komutunun önüne ekleyin:
AGNES_API_KEY=your-api-key ./start.sh
```

### Yöntem 3: API ile ayarlama

Web arayüzünde doldurmaya eşdeğerdir — betik tabanlı yapılandırma için uygundur.

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## Key'in Çalıştığını Nasıl Doğrulayabilirsiniz

- Kaydedin ve oluşturmaya başlayın — key yanlışsa oluşturma 401 hatası döndürür.
- Key'in etrafına fazladan boşluk kopyalamayın; fazladan bir boşluk kimlik doğrulamayı bozar.

## Key'i Nerelerde Kullanabilirsiniz

- Resmî web sitesi çevrimiçi demo (kurulum yok — key'i yapıştırın ve başlayın)
- Yerel olarak dağıtılan Agnes Video Generator (kendi kendine barındırma rehberine bakın)
- Web tabanlı Studio (sahneleri tarayıcınızda birleştirin)
- Doğrudan Agnes API çağrıları (API dokümanlarına ve çağrı rehberine bakın)

## 3 dakikada tamam — hemen yaratmaya başlayın

Key'i aldıktan sonra en hızlı deneme yolu resmî çevrimiçi demodur — kurulacak yazılım yoktur.

[Çevrimiçi Demo'yu aç →](https://video.lichuanyang.top/tr/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/tr/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top