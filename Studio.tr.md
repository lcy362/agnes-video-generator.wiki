> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Studio.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Studio) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Studio.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Studio.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Studio.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Studio.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Studio.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Studio.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Studio.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Studio.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Studio.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Studio.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Studio.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Studio.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Studio.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Studio.fa)

# "Yapay zekâ ile çevrimiçi ücretsiz kısa video oluşturmak" ne demek?

Yapay zeka çevrimiçi olarak ücretsiz olarak kısa videolar oluşturur ve bu oynanış şeklidir: yazılım indirmenize veya düzenleme yapabilmenize gerek yoktur, doğrudan tarayıcıya bir metin parçası girin (hikaye, ürün tanıtımı, sözlü komut dosyası işe yarar) ve yapay zeka otomatik olarak sahne bölümünü tamamlar. Videoları bölüm bölüm oluşturun ve son olarak yerel olarak tam bir kısa videoya birleştirin. FreeShortVideo Studio (ücretsiz kısa video atölyesi) bu tür ürünlerin temsilcisidir: tamamen ücretsiz, saf web sayfası çalıştırma, yapay zeka senaristleri yaratıcılığı otomatik olarak 2-5 sahneye böler, her sahne bağımsız olarak 5 saniyelik bir klip oluşturur ve son olarak tarayıcıya yerel olarak eklemek ve dışa aktarmak için ffmpeg.wasm birleşik çözünürlüğünü kullanın, tüm süreç boyunca GPU veya kredi kartı bağlamaya gerek yoktur.

> 📖 **Official page:** ["Yapay zekâ ile çevrimiçi ücretsiz kısa video oluşturmak" ne demek?](https://video.lichuanyang.top/tr/studio)
> 🔗 **原文链接：** https://video.lichuanyang.top/tr/studio

## 3 adımda çevrimiçi ücretsiz kısa video oluşturun

1. **Fikrinizi girin**

Video temanızı tek cümleyle anlatın, ör. "Şehirde sıcak bir yuva bulan sokak kedisinin iyileştirici hikâyesi." Ne kadar spesifik olursanız sahneler o kadar tutarlı olur.
2. **Yapay zekâ sahneleri ayırır ve oluşturur**

Yapay zekâ fikrinizi 2-5 sahneye böler ve her klibi metinden videoya (agnes-video-2.5-flash) ile üretir, klip başına yaklaşık 3-5 dakika, 16:9, 9:16 veya 1:1.
3. **Birleştirin ve indirin**

Tüm sahneler hazır olduğunda video tek bir çözünürlükte ölçeklenir ve yerel olarak final kısa videoda birleştirilir — tek tıkla indirin.

## Neden burada çevrimiçi ücretsiz kısa video oluşturmalısınız

- **Tamamen ücretsiz** — Sadece ücretsiz bir Agnes API Key kullanın — abonelik yok, kredi kartı yok, gizli ücret yok.
- **Çok sahneli hikâyeler** — Yapay zekâlı senaryo yazarı fikrinizi tutarlı olay akışıyla 2-5 sahneye böler ve daha eksiksiz kısa videolar üretir.
- **Kurulum yok, GPU yok** — Tamamen tarayıcıda çalışır. Oluşturma bulutta gerçekleşir; kurulacak bir şey ve yüksek donanımlı ekran kartı gerekmez.
- **Devam ettirme ve görev listesi** — Projeler ve ilerleme tarayıcınızda kaydedilir. Kesintiye uğrayan görevler kaldığı yerden istediğiniz zaman devam ettirilebilir.
- **Otomatik yeniden deneme** — Gönderimler başarısızlıkta doğrusal bekleme ile yeniden dener; yoklama otomatik kurtarılır ve her sahne için başarı en üst düzeye çıkarılır.
- **Dikey yayın dostu** — 9:16 dikey çıktı, TikTok, YouTube Shorts, Instagram Reels ve diğer dikey kısa video platformlarına uygundur.

## Web Stüdyosu vs. yerel free-short-video paketi

| Özellik | FreeShortVideo Studio (Web) | free-short-video (npm / Docker yerel) |
| --- | --- | --- |
| Kurulum | Kurulum yok — tarayıcıda açın | npm tek satır veya Docker dağıtımı |
| Nerede çalışır | Bulut oluşturma + yerel tarayıcı birleştirme | Makinenizde kendi kendine barındırma |
| Yapay zekâ seslendirme ve altyazı | v1'de yok, planlandı | Yerleşik Edge-TTS seslendirme ve altyazı |
| En uygun olduğu kişiler | Kurulum gerektirmeyen çözüm isteyen yaratıcılar | Geliştiriciler ve kendi kendine barındıranlar |
| Maliyet | Ücretsiz (ücretsiz Agnes Key'inizi getirin) | Ücretsiz ve açık kaynak (MIT) |

## Aynı ürün ailesi: yerel free-short-video paketi

FreeShortVideo Studio, free-short-video ürün ailesinin web sürümüdür. Yerel sürüm, yerleşik yapay zekâ seslendirme ve altyazı içeren bir npm paketi / Docker imajı olarak dağıtılır; kendi kendine barındırmayı tercih eden geliştiriciler ve yaratıcılar için idealdir. Her iki sürüm de aynı ücretsiz Agnes AI modellerini paylaşır — birbirini tamamlar ve tamamen ücretsizdir.

## SSS: yapay zekâ ile çevrimiçi ücretsiz kısa video oluşturma

**FreeShortVideo Studio gerçekten ücretsiz mi?**

Evet, tamamen ücretsiz. Arayüze ücretsiz bir Agnes API Key eklemeniz yeterli (yalnızca yerel tarayıcınızda saklanır). Ödeme yok, kredi kartı yok.

**Herhangi bir yazılım kurmam gerekir mi?**

Hayır. Saf bir web aracıdır — bilgisayarınızda veya mobil tarayıcınızda açın ve başlayın. Oluşturma bulutta, birleştirme tarayıcınızda yerel olarak gerçekleşir.

**Oluşturulan video ne kadar uzun?**

Yapay zekâ fikrinizi 2-5 sahneye böler, her biri 5 saniyelik bir klip üretir. Final video yaklaşık 10-25 saniyedir, sosyal medya için idealdir.

**Oluşturma ne kadar sürer?**

Sahne ayrımı yaklaşık 10-20 saniye; her video klibi yaklaşık 3-5 dakika. Sahneler seri olarak gönderilir (dakikada 1) ve tamamlandığında otomatik birleştirilir.

**Dikey (9:16) videoları destekliyor mu?**

Evet. 16:9 yatay, 9:16 dikey veya 1:1 kare seçebilirsiniz. 9:16, TikTok, YouTube Shorts, Instagram Reels ve benzeri platformlara uygundur.

**Sayfayı kapatırsam görevim kaybolur mu?**

Hayır. Görev listesi ve ilerleme tarayıcı localStorage'ında saklanır. Sayfayı yeniden açın ve kaldığınız yerden devam edin.

**Oluşturulan videoları ticari olarak kullanabilir miyim?**

Kullandığınız Agnes API Key'inin koşullarına bağlıdır. Ticari kullanımdan önce Key'inizin lisans kapsamını kontrol edin.

**Yerel free-short-video paketinden farkı ne?**

Web sürümü hiçbir kurulum gerektirmez ve kutusundan çıktığı gibi çalışır; yerel npm / Docker sürümü kendi kendine barındırma için yapay zekâ seslendirme ve altyazı ekler. İkisi de aynı ücretsiz Agnes AI modellerini paylaşır.

## Official Resources

- Official page: https://video.lichuanyang.top/tr/studio
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top