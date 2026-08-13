> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fa)

> ⚠️ **Bu sayfa taşındı. Resmi web sitesi bu içeriği artık şu adreste sunuyor:** [Agnes Modeli API Rehberi](https://video.lichuanyang.top/tr/api-docs)。对应 wiki 页面：[[API-Docs.tr]]。
> 🔗 **New official page:** https://video.lichuanyang.top/tr/api-docs

# Agnes Modeli API Rehberi

Agnes video modelini doğrudan HTTP ile çağırın — üçüncü taraf araç yok, eksiksiz Python örnekleri dahil

## Ön Koşullar

API'yi çağırmadan önce şunlara ihtiyacınız var:

- Geçerli bir Agnes API Anahtarı (Agnes Cloud Platform'dan alın)
- Temel HTTP isteği bilgisi (Python örnekleri verilmiştir, herhangi bir dil çalışır)

## API Uç Noktası

Kimlik Doğrulama — Tüm API istekleri başlıkta Bearer Token kimlik doğrulaması gerektirir:

## İstek Gövdesi

Aşağıdaki JSON parametreleriyle bir POST isteği gönderin:

| Parametre | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| string | string | Evet | Video açıklama metni (İngilizce veya Çince), önerilen 20-200 karakter |
| number | string | Hayır | Saniye cinsinden video süresi, varsayılan 5, aralık 3-30 |
| string | string | Hayır | Çözünürlük: 720p / 1080p, varsayılan 1080p |
| string | string | Hayır | Video stili: cinematic / anime / realistic / abstract |
| boolean | string | Hayır | Yapay zekâ anlatımı üret, varsayılan false |
| string | string | Hayır | Anlatım dili: zh / en / ja / ko vb., narration=true gerektirir |
| boolean | string | Hayır | Altyazı üret, varsayılan false |

## Eksiksiz Python Örneği

Eksiksiz bir Python örneği — görev gönder, durumu sorgula, videoyu al:

Kod yazmak istemiyor musunuz? — Yukarıdaki tüm API çağrıları — kimlik doğrulama, parametre derleme, durum sorgulama, hata yeniden denemeleri — Agnes Video Generator tarafından sizin için zaten halledilir. Tarayıcınızı açın, fikrinizi yazın ve tek tıkla video üretin. Agnes video modelini kullanmanın en basit yoludur.

## Official Resources

- Official page: https://video.lichuanyang.top/tr/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top