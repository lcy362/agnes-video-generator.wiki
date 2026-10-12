> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fa)

# Manuel Mod Rehberi

Üretim kontrol noktalarında duraklayıp ürünleri gözden geçirin veya iyileştirin — otomatik vibe için, manuel hassas çıktı için.

Agnes Video Generator artık bir Manuel Mod sunuyor: varsayılan Otomatik Mod tüm hattı tek geçişte çalıştırır; «bir fikir ver ve vibe ile üret» için ideal. Manuel Mod seçtiğiniz kontrol noktalarında duraklar; ara ürünleri onaylayabilir, değiştirebilir veya yeniden üretebilirsiniz — net hedefli işler için ideal ve daha güçlü harici AI veya diğer araçlara ürünleri vererek sonucu iyileştirebilirsiniz.

> 📖 **Official page:** [Manuel Mod Rehberi](https://video.lichuanyang.top/tr/guides/manual-mode)
> 🔗 **原文链接：** https://video.lichuanyang.top/tr/guides/manual-mode

## Otomatik Mod vs Manuel Mod

İki mod da aynı hattı kullanır — tek fark yol üzerinde durup inceleyip incelememenizdir:

### Otomatik Mod — vibe video generating

Bir fikir girin ve tüm hat tek geçişte çalışsın: storyboard → referanslar → klipler → seslendirme → altyazı → final, müdahalesiz.

- Bir fikirden vibe üretimi (vibe video generating) için ideal
- Sıfır manuel iş, tek tıkla çıktı
- Sonuçlarda biraz rastgelelik — fikir keşfi için harika

### Manuel Mod — precise output

Kontrol noktalarında duraklayıp her ürünü onaylayın veya iyileştirin. Storyboard’u ayarlayın, seslendirmeyi cilalayın, altyazıyı düzeltin, klipleri iyileştirin — veya ürünleri daha güçlü harici AI’ya verip sonucu geri yükleyin.

- Net tanımlı çıktı beklentileri için ideal
- Her aşama önizlenebilir, değiştirilebilir veya yeniden üretilebilir
- Daha güçlü harici AI / ffmpeg / PIL ile çalışır

## Manuel Mod nerede duraklar

Duraklama noktaları görev türüne göre değişir: yaratıcı uzun videolar (creative) ince kontrol noktalarını destekler — ürün üreten her aşama duraklayabilir; el yazması, şiir, sunucu ve diğer türler standart noktaları kullanır. Görev oluştururken istediğiniz noktaları işaretleyin:

### İnce kontrol noktaları (Yaratıcı video)

- **Görüntü analizi image_analysis** — Referansları ve bitiş görsellerini analiz et
- **Hikaye story** — Konuyu oluştur
- **Senaryo script** — Storyboard senaryosu ve seslendirme metnini oluştur
- **Karakter referansı character_ref** — Karakter referans görselini oluştur
- **Bitiş görseli promptları end_frame_prompts** — Her sahne için bitiş görseli promptları oluştur
- **Bitiş görselleri end_frame_gen** — Bitiş görsellerini önceden oluştur
- **Video klipler videos** — Her sahnenin video klibini önizle ve iyileştir
- **Seslendirme audio** — Seslendirmeyi dinle; gerekirse yeniden sentezlemeden önce metni cilala
- **Altyazı subtitle** — Zamanlama ve satır sonlarını kontrol et
- **Final final** — Nihai birleştirilmiş videoyu onayla

### Standart kontrol noktaları (El yazması / Şiir / Sunucu)

- **Storyboard scenes** — Senaryoyu, görsel açıklamaları ve seslendirme metnini gözden geçir veya optimize et
- **Referanslar references** — Karakter referans görselini kontrol et (sunucu)
- **Video klipler videos** — Her sahnenin video klibini önizle ve iyileştir
- **Seslendirme audio** — Seslendirmeyi dinle; gerekirse yeniden sentezlemeden önce metni cilala
- **Altyazı subtitle** — Zamanlama ve satır sonlarını kontrol et
- **Final final** — Nihai birleştirilmiş videoyu onayla

## Bir ürünü işlemenin dört yolu

Duraklamada, mevcut ürünü işlemek için bir yol seçin:

- **🤖 AI benim için değiştirsin** — Değişiklik isteği yazın (ör. «sahne 2’yi daha sinematik yap»), model doğrudan değiştirir, diff’i inceleyip uygulayın.
- **✏️ Kendim düzenleyeyim** — Ürünün yolunu kopyalayın, yerel olarak düzenleyin (JSON / altyazı / görsel / video), ardından «değişti, devam» deyin.
- **🤝 Harici Ajan** — İş birliği promptunu daha güçlü yerel bir ajana (ör. TraeCode / CodeBuddy CLI) kopyalayın, sonucu geri yükleyip devam edin.
- **💻 Çevrimiçi düzenleyici** — Metin ürünlerini (senaryo / seslendirme / altyazı) düzenleyicide doğrudan düzenleyin, orijinaliyle istediğiniz zaman karşılaştırın, kaydedip devam edin.

## Yalnızca etkilenen adımlar yeniden çalışır

Değişiklikten sonra sistem, ürün düzeyindeki bağımlılık grafiğine göre hassas şekilde yeniden çalıştırır: seslendirmeyi değiştir → sadece ses/altyazı/final; görsel açıklamaları değiştir → sadece referanslar/video/final. Etkilenmeyen ürünler aynen korunur.

## Çalışırken her an geçiş yapın

Otomatik bir görev tek tıkla manuele geçer (sonraki güvenli noktada duraklar); duraklatılmış manuel görev otomatiğe dönebilir (duraklama noktalarını temizler ve hemen tamamlar).

## Nasıl seçilir: otomatik mi manuel mi?

Tek bir doğru cevap yok — size uyanı seçin:

- Hızlı çıktı ve fikir keşfi → Otomatik Mod, vibe üretimi
- Net görsel / stil / ses beklentileri → Manuel Mod, her ürünü ince ayarlayın
- Model varsayılanının ötesinde sonuç → Manuel Mod + daha güçlü harici AI veya araçlar

## Varsayılan duraklama noktaları

Görev oluştururken varsayılan duraklama noktaları türe göre otomatik doldurulur (eklenebilir/çıkarılabilir; işaretlenmeyenler otomatik geçer):

- Yaratıcı video: hikaye, senaryo, karakter referansı, klipler, altyazı
- El yazması / Şiir: storyboard, klipler, altyazı
- Sunucu: storyboard, klipler

## Manuel modun desteklenmediği durumlar

Basit (tek çekim) metinden videoya ve basit görüntü türleri manuel modu desteklemez (ürünler yalnızca tamamlandıktan sonra listelenir).

## Kendi Skills'lerinizi yeniden kullanın

Manuel Modda ne kadar çok çalışırsanız prompt'larınız, betikleriniz ve iş akışlarınız o kadar tekrar eder. Bunları yeniden kullanılabilir Skills'lere dönüştürün ki süreciniz ve alışkanlıklarınız herhangi bir AI ajanına veya aracına geçebilsin.

Flint — aynı yazarın yerel-öncelikli, açık kaynaklı AI Skills yöneticisi — Skills'lerinizi symlink/kopyalama yoluyla merkezileştirir, etiketler, tekrarları giderir ve herhangi bir ajan veya proje dizinine dağıtır. Dosyalarınız, varlıklarınız — asla kilitlenmez.

- [Flint'i GitHub'da keşfedin](https://github.com/lcy362/flint)

## Üretmeye başlayın

Çevrimiçi demo Otomatik Mod kullanır; Manuel Mod masaüstü özelliğidir — indirin ve görev oluştururken «Manuel» seçerek kontrol noktası duraklamalarını deneyimleyin.

- [Çevrimiçi demoyu aç](https://video.lichuanyang.top/tr/demo)
- [Masaüstü sürümünü indir](https://github.com/lcy362/agnes-video-generator)

## Official Resources

- Official page: https://video.lichuanyang.top/tr/guides/manual-mode
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top