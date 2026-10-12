> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fa)

# Ücretsiz token: metin modeli API’lerini bedavaya almanın iki yolu

AMD Radeon Cloud ve OpenRouter ücretsiz modellerini Agnes Video Generator’ın metin sağlayıcısına bağlayın, AI senaryo ve promptları sıfır maliyetle çalıştırın

v7.0.0’dan itibaren Agnes Video Generator’ın metin üretim katmanı üçüncü taraf sağlayıcıları kabul ediyor. AI senaryo, sahne promptları, şiir bölümleme, metin bölütleme ve görsel promptu yeniden yazma artık yerleşik Agnes modelinde çalışmak zorunda değil; kendi ayarladığınız ücretsiz bir modelde çalışabilir. Şu anda iki seçenek işe yarıyor: AMD’nin resmî ücretsiz model API’si Radeon Cloud ve ID’si `:free` ile biten OpenRouter ücretsiz modelleri.

> 📖 **Official page:** [Ücretsiz token: metin modeli API’lerini bedavaya almanın iki yolu](https://video.lichuanyang.top/tr/guides/free-tokens)
> 🔗 **原文链接：** https://video.lichuanyang.top/tr/guides/free-tokens

## İki ücretsiz seçenek

### AMD Radeon Cloud — AMD’nin resmî ücretsiz model API’si

Metin modelleri için şu anda AMD Radeon Cloud’u öneriyoruz — AMD’nin resmî ücretsiz model API’si. Diğer sağlayıcıların ücretsiz modelleri de destekleniyor (ücretliler de çalışır ama gerekmiyor).

- Anahtar nasıl alınır: Token Factory’ye giriş yapın ve Public Free Model APIs’i açın (telefon, e-posta veya GitHub girişi yeterli — kredi kartı gerekmez).
- OpenAI uyumlu protokolü seçin ve aşağıdaki Base URL’yi kullanın.
- Ücretsiz paylaşımlı uç nokta birkaç yaygın model sunar (ör. DeepSeek-V4-Flash, Qwen3.8-Flash-Next, MiniCPM5-1B); tek anahtar hepsi için geçerli — güncel listeyi sayfadan kontrol edin.
- Not: paylaşımlı uç nokta anahtar ve IP başına sınırlıdır ve günlük üst sınırı vardır; hata ayıklama ve hafif metin işleri için uygundur, yüksek eşzamanlı üretim API’si için değil.

**Base URL (OpenAI uyumlu protokol)**: `https://developer.amd.com.cn/radeon/api/v1`

- [Token Factory’den anahtar alın](https://developer.amd.com.cn/radeon/modelapis)

### OpenRouter — Ücretsiz model toplayıcı ağ geçidi

OpenRouter birçok sağlayıcının modelini tek bir OpenAI uyumlu uç nokta arkasında toplar ve bunların çoğunda ücretsiz varyant bulunur: model ID’si `:free` ile bitiyorsa ücretsiz çağırabilirsiniz ve tek anahtar tüm modeller için geçerlidir. Aynı anda çok model istediğinizde veya yazım tarzlarını karşılaştırmak istediğinizde pratiktir.

- Anahtar nasıl alınır: OpenRouter’a kaydolun (Google veya GitHub girişi yeterli), ardından Keys sayfasında bir API anahtarı oluşturun — kredi kartı gerekmez.
- Ücretsiz model örnekleri: `z-ai/glm-5.2:free`, `qwen/qwen3.8-27b:free`, `google/gemma-4-31b-it:free`, `nvidia/nemotron-3-super-120b-a12b:free` ve daha fazlası; liste zamanla değişir, resmî ücretsiz model listesine bakın.
- Hız limitleri: ücretsiz varyantlarda dakika ve gün başına istek sınırı vardır, hesabın geçmişte aldığı kredilere göre kademelenir ve ek hesap ya da anahtar bunları aşamaz; üst sağlayıcı da 429 dönebilir, bu durumda yeniden denemek yeterlidir.
- Kullanım: protokol yine OpenAI uyumlu, Base URL aşağıda, ve model id’sini (`:free` sonekiyle) sağlayıcının model listesine yazmanız yeterli.

**Base URL (OpenAI uyumlu protokol)**: `https://openrouter.ai/api/v1`

- [OpenRouter’da anahtar oluşturun](https://openrouter.ai/keys)

## Kendi sunucunda barındırılan sürüme bağlama

1. 1. AMD veya OpenRouter’dan ücretsiz bir anahtar alın.
2. 2. Kendi sunucunda barındırılan 7.0.0 veya daha yeni sürümü çalıştırın (web Studio hâlâ yerleşik Agnes metin modelini kullanıyor ve üçüncü taraf sağlayıcıları açmadı).
3. 3. Yerel web arayüzünü açın (varsayılan http://localhost:8765), ayarlarda Sağlayıcı Yönetimi’ne gidin ve Sağlayıcı ekle’ye basın.
4. 4. OpenAI uyumlu protokolü seçin, ilgili Base URL ile anahtarınızı yapıştırın, Al ile modelleri çekin ya da id’yi elle yazın; kaydedip metin modelini o sağlayıcının modeline geçirin.

## Akılda tutulması gerekenler

- Bu olanak şu an yalnızca kendi sunucunda barındırılan sürümde (v7.0.0 ve üzeri) var: web Studio hâlâ yerleşik Agnes metin modelini kullanıyor, desteği sonraki sürümlerde gelecek.
- Ücretsiz kotalar sınırlıdır ve her an değişebilir: önce küçük bir işle deneyin, sonra her gün güvenip güvenmeyeceğinize karar verin.
- Anahtarlar yalnızca kendi barındırdığınız kurulumda (veya tarayıcınızda) kalır ve bu siteye yüklenmez — yine de anahtarı herkese açık paylaşmayın.
- Görsel ve video modelleri için henüz uygun ücretsiz bir alternatif yok, bu yüzden yapılandırılamıyorlar; iyi bir model biliyorsanız GitHub Issue veya Discussion açın.

## Üretmeye başlayın

Ücretsiz metin modeli ayarlandığında AI senaryo, sahne promptları ve görsel promptları kendi sağlayıcınızdan geçer, video üretimi ise ücretsiz kalır.

- [Web Studio’yu aç](https://video.lichuanyang.top/tr/studio)
- [Kendi sunucunda barındırma rehberi](https://video.lichuanyang.top/tr/guides/self-hosting)

## Official Resources

- Official page: https://video.lichuanyang.top/tr/guides/free-tokens
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top