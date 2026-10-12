> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Bu projeyi bir yapay zekâ ajanı yönetsin

«Ajan projeyi okusun»dan «tüm ajanlarda tek beceri seti»ne — üç kademe

Bu projede yapay zekâ kodlama asistanları için yazılmış bir AGENTS.md var: bu tek belgeyi okuyan ajan projeyi kurar, video üretir ve bir çalışmanın neden başarısız olduğunu bulur. «Önce öğrenme» adımını atlamak için beceri setini kurun. Birden çok ajan arasında geçiş yapıyorsanız üçüncü kademe var.

> 📖 **Official page:** [Bu projeyi bir yapay zekâ ajanı yönetsin](https://video.lichuanyang.top/tr/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/tr/guides/agent-skills

## Üç kademe

### 1. Kademe 1: ajanı bu depoya yönlendirin

Depoda ortam gereksinimleri, dört katmanlı kurulum doğrulama listesi ve ortak kurallar (günlük önekleri, yeniden deneme modeli, i18n kuralları) içeren AGENTS.md var. Depoyu klonlayın ve aşağıdaki cümleyi ajanınıza verin.

> Bu projedeki AGENTS.md dosyasını oku, bağımlılıkları kur, API anahtarını yapılandır ve sunucuyu başlat.

> Kurulum doğrulama kontrollerini çalıştır.

Sınır: AGENTS.md depoda durur, bu yüzden ajanın ona erişebilmesi gerekir — ayrıca hem kod değişikliğini hem de projeyi yönetmeyi kapsar.

### 2. Kademe 2: beceri setini kurun

Beceri seti günlük işleri üç hazır beceride toplar, böylece ajan projeyi baştan çözmek zorunda kalmaz. İçinde yalnızca belge ve küçük betikler var — hizmet kodu yok ve hiçbir anahtar bunlardan geçmez.

**Üç beceri**

- Kullanım: kurulum, mod seçimi, görev gönderme ve izleme, manuel mod kontrol noktalarında çıktıları düzenleme
- Sorun giderme: bir başarısızlığın gerçek nedenini ve düzeltmeye değip değmediğini bulma
- Katkı: kodu değiştirme ve PR’ı CI’dan geçirme

**Önerilen: flint ile kurun**

flint yerel öncelikli, açık kaynaklı bir beceri yöneticisidir: becerileri tek yerde tutun, bir kez kaydedin ve her ajan ya da proje dizinine dağıtın. Yalnızca yerel kaynakları okur, sizin için asla clone yapmaz — kaydedeceğiniz kaynak yukarıda clone edilen dizindir. Açık kaynak ve ücretsiz, bir yıldız memnuniyet verir.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory
```

**Ya da: elle kopyalayın (flint olmadan)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

Aynı beceriler sıradan dizinlerdir — projenin .agents/skills/ dizinine kopyalayın (o dizini okuyan her ajan). Bedeli: her projede ve her yeni ajanda tekrarlamak.

**Kurduktan sonra sonuç isteyin**

- Görevim başarısız oldu — nedenini bul ve düzeltmeye değip değmeyeceğini söyle.
- Yaratıcı video sessiz çıktı. Anlatım ve altyazı istiyorum — ayarla ve çalıştır.
- Bitirdiğim görevi al, storyboard komutlarını iyileştir, sonra yalnızca etkilenen kısmı yeniden üret.

- [Beceri deposu](https://github.com/lcy362/agnes-video-generator-skills)
- [Tam kılavuz (depo belgeleri)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### 3. Kademe 3: tek beceri seti, tüm ajanlar

Birden çok ajan arasında geçiş yapıyorsanız beceri deposunu flint’e bir kez kaydedin — yerel öncelikli bir beceri yöneticisi: becerileri kullandığınız her ajan ve proje dizinine symlink veya kopya ile ulaştırır. Her şey yerelde çalışır: bulut, hesap ve telemetri yok.

- [Flint](https://github.com/lcy362/flint)

## Ajanın en çok yardımcı olduğu yer: manuel mod

Manuel mod akışı bir kontrol noktasında duraklatır: ajan çıktı bildirimini okur, dosyayı yerinde düzenler, hangi sonraki adımların yeniden çalışacağını gösterir ve onaylar. «Anlatımı düzelt» tek bir istek hâline gelir.

- [Manuel mod kılavuzu](https://video.lichuanyang.top/tr/guides/manual-mode)

## Üçünün farkı

- AGENTS.md — bu projenin kodunu değiştirmek için
- Beceri seti — bu projeyi yönetmek için
- Bu sayfa — sitenin atıf yaptığı yetkili özet

## Hemen başlayın

Ajan şart değil: web Studio kurulum istemez ve kendi sunucunuzdaki sürüm en yeteneklisidir.

- [Kendi sunucunda barındırma](https://video.lichuanyang.top/tr/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/tr/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/tr/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top