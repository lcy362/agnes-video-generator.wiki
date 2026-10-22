> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Bu projeyi bir yapay zekâ ajanı yönetsin

Bir yetenek kurun, sonra sadece istediğiniz sonucu söyleyin

Yetenek kendi başına çalışır: servisi kurar, videoyu üretir ve hatanın nedenini kendisi bulur; bu proje yalnızca onun sürdüğü motordur. Bu depoyu clone etmez, hiçbir komutu ezberlemezsiniz.

> 📖 **Official page:** [Bu projeyi bir yapay zekâ ajanı yönetsin](https://video.lichuanyang.top/tr/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/tr/guides/agent-skills

## Ne yapar: tek döngü

- Kur: ortamı yokla, onay al, servisi `~/.agnes-video` altına kur, başlat ve doğrula
- Üret: ardışık düzeni seç, API anahtarını güvenle al, görevi gönder ve ilerlemeyi bildir
- Teslim et: dosyayı çıktı dizinine kopyala; yol, süre ve çözünürlüğü bildir
- Teşhis et: hata durumunda kanıt topla ve yapılandırma, upstream kapasitesi veya gerçek hata olarak sınıflandır
- Düzelt: onayından sonra küçük bir hatayı gider, ön kontrolden geçir ve PR aç

## Kurulum: iki komut

**Önerilen: flint ile kurun**

flint, yerel öncelikli ve açık kaynak bir yetenek yöneticisidir: bu yeteneği bir kez kaydedin, herhangi bir ajan veya proje dizinine dağıtın. Yalnızca yerel kaynaklarla çalışır ve sizin yerinize asla clone yapmaz; kaynak olarak yukarıda clone ettiğiniz dizini gösterirsiniz. Ücretsiz ve açık kaynak; yıldız memnuniyetle karşılanır.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**Ajan hizmeti kendisi kurar**

Yetenek servisi gerektiğinde kurup başlatır; önceden clone gerekmez. Çalışma ortamı, yapılandırma ve bitmiş videolar tek bir veri kökünde kalır, sonraki çalıştırmalar hiçbir şey kurmaz.

**Ya da: elle kopyalayın (flint olmadan)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

Aynı yetenek sıradan bir dizindir: projenin .agents/skills/ altına kopyalayın (o dizini okuyan her ajan kullanabilir). Bedeli: her proje ve her yeni ajan için tekrarlamak.

## Kurduktan sonra sonuç isteyin

- Görevim başarısız oldu — nedenini bul ve düzeltmeye değip değmeyeceğini söyle.
- Yaratıcı video sessiz çıktı. Anlatım ve altyazı istiyorum — ayarla ve çalıştır.
- Bitirdiğim görevi al, storyboard komutlarını iyileştir, sonra yalnızca etkilenen kısmı yeniden üret.

- [Beceri deposu](https://github.com/lcy362/agnes-video-generator-skills)
- [Tam kılavuz (depo belgeleri)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## Ajanın en çok yardımcı olduğu yer: manuel mod

Manuel mod akışı bir kontrol noktasında duraklatır: ajan çıktı bildirimini okur, dosyayı yerinde düzenler, hangi sonraki adımların yeniden çalışacağını gösterir ve onaylar. «Anlatımı düzelt» tek bir istek hâline gelir.

- [Manuel mod kılavuzu](https://video.lichuanyang.top/tr/guides/manual-mode)

## Hemen başlayın

Ajan şart değil: web Studio kurulum istemez ve kendi sunucunuzdaki sürüm en yeteneklisidir.

- [Kendi sunucunda barındırma](https://video.lichuanyang.top/tr/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/tr/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/tr/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top