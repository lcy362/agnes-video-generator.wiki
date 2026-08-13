> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fa)

# Beş Mod İçin Prompt Yazma

Metinden videoya, yaratıcı uzun video, el yazması video, şiir videosu ve dijital sunucu — her modun yazımı ayrı

İstemi yazmadan önce hangi modu kullanmak istediğinizi açıkça düşünün: Vincent videosu (tek bölümlü açıklama, ana gövdeyi kilitlemek için referans resimleri de eklenebilir), yaratıcı uzun video (hikaye çizgisi + sahne listesi), uzun el yazması videosu (tüm el yazması otomatik olarak bölünür) Paragraf), şiir videosu (orijinal şiiri cümle cümle bölüp ekran oluşturun) veya dijital yayın (referans görüntü resimleri + sözlü yayın yazmaları, dublaj ve altyazılar otomatik olarak oluşturulur, ayrıntılar için bkz. "Anlatım ve Altyazılar"). Beş modun her birinin kendine özgü vurguları vardır ve bunları aşağıda tek tek ele alalım. Tüm modlar aynı sınırlama setine tabidir: yaklaşık 16 istek/dakika, maksimum 720p, tek bir çekim için maksimum 20 saniye.

> 📖 **Official page:** [Beş Mod İçin Prompt Yazma](https://video.lichuanyang.top/tr/guides/prompt-tips)
> 🔗 **原文链接：** https://video.lichuanyang.top/tr/guides/prompt-tips

## Beş mod, beş yöntem

Her modda promptun odak noktası farklıdır.

| Mode | What to write | Try an example |
| --- | --- | --- |
| Metinden videoya (tek paragraf) | Tek paragrafta sahnenin doğrudan tarifi: konu, eylem, arka plan, ışık. Seslendirme satırı gibi yazın — çizilebilir kelimeler. Konuyu sabitlemek için bir referans görsel ekleyebilirsiniz (görselden videoya). | Örnek: basit metin videosu |
| Yaratıcı uzun video (çok çekimli) | Tek satır hikâye + her sahnenin listesi: zaman, yer, karakter, eylem, atmosfer. Model her sahneyi üretip birleştirir. | Örnek: yaratıcı uzun video |
| El yazması video (uzun) | Makalenin tamamını yapıştırın: yapay zekâ okuma süresine göre böler, her bölüm için görsel üretir, sonra ortak seslendirme ve altyazı ekleyip birleştirir. Açıklamalar ve kurs içerikleri için ideal. | Örnek: el yazması video |
| Şiir videosu | Bir şiir girin, AI dize dize böler: orijinal dize okunur ve altyazılanır, görseller her dizenin anlamına göre üretilir ve atmosferik bir kısa filmde birleştirilir. Klasik şiir ve ruh hali animasyonu için ideal. | Örnek: şiir videosu |
| Dijital sunucu | Referans yüz + okunacak metin. Yüz görselden, ton metinden gelir; seslendirme ve altyazı otomatiktir. Anlatım, öğretici ve haber için uygundur. | Örnek: sunucu |

## Genel yazma ipuçları

**Somut yazın**

Soyut kelimeleri çizilebilir görüntüye çevirin. «Güzel kadın» değil, «yağmurda ıslak istasyonda kırmızı elbiseli dönen kadın».

**Bir cümle bir sahne**

Nokta ve noktalı virgülle sahne ile ritmi bölün; her cümlede tek eylem. Tek cümlede üç olayı sıkıştırmayın.

**Işık ve açıyı yazın**

Işık kaynağı, kontrast, derinlik ve kamera açısını belirtin (sıcak arka ışık, dar alan derinliği, elde çekim). Işık doğruysa kalite yükselir.

**Stili ilk satırda belirleyin**

Başta tüm videonun stilini tek cümleyle verin: neon cyberpunk, sulu boya vb. Stil sabit olursa sonraki sahneler de uyumlu olur.

## Sık yapılan hatalar

- **Tek promptta çok sahne** — «Patlama + kovalama + aşk» tek cümlede — model rastgele birini seçer, sahne bozulur. Her seferinde tek sahne yazın.
- **Yalnızca sıfat** — «Güzel, muhteşem» bir yorumdur, emir değil. Bunları ışık, kompozisyon, hareket ve çerçeveye çevirin.
- **Konunun tutarlılığını unutmak** — Her sahnede yüz değişiyorsa konu sabitlenmemiştir. Referans görsel verin veya özellikleri tekrarlayın.

## Demo'da deneyin

İpuçlarına göre bir satır yazın, Demo'ya yapıştırın, hemen üretsin. Ücretsiz.

- [Demo'yu aç →](https://video.lichuanyang.top/tr/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/tr/guides/prompt-tips
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top