> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fa)

# Video API'si: Ücretsiz AI video ve görsel API

Metni videoya dönüştürmek için iki satırlık istek kullanın: Görevi gönder → Durumu anket et → Videoyu al. Ücretsiz, ekran kartı gerektirmez ve geliştirici dostu.

Agnes açık API (temel URL https: / /apihub.agnes-ai.com), ücretsiz video ve resim modelleri için programlama arayüzü sağlar. Tipik kullanım şu şekildedir: önce bir görev oluşturmak için gönderin, ardından tamamlanana kadar durumu sorgulayın ve son olarak döndürülen video_url'den bir film indirin. Taşıyıcı sertifikasyonunun tamamı, hız sınırı dakikada 16 kez, 429'a çarpırsa otomatik olarak geri çekilecek ve tekrar deneyecektir.

> 📖 **Official page:** [Video API'si: Ücretsiz AI video ve görsel API](https://video.lichuanyang.top/tr/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/tr/api-docs

## API Uç Noktaları

| Method | Endpoint | Açıklama |
| --- | --- | --- |
| POST | /v1/videos | Video görevi oluşturur: body model, prompt, width/height, num_frames, frame_rate. |
| GET | /agnesapi | video_id ile durum toplar; status, progress ve video_url döner. |
| POST | /v1/images/generations | Görsel görev oluşturur (agnes-image-2.5-flash). |
| GET | /v1/models | Mevcut metin, görsel ve video modellerini listeler. |

## API Özellikleri

- Tamamen ücretsiz, GPU yok
- Tek anahtar metin, görsel ve video
- Asenkron görevler ~30 sn'de bir okunur (maks 15 dk)
- Türkçe ve birçok dilde prompt destek
- 720p'ye kadar çözünürlük, kare ve süre seçimi
- Dakikada 15 istek sınırı ve otomatik geri çekilme

## Hızlı Başlangıç Örneği

```python
# Step 1 — create a video job
import requests, time

API_KEY = "your-api-key"   # get it free at platform.agnes-ai.com
BASE = "https://apihub.agnes-ai.com"

headers = {"Authorization": f"Bearer {API_KEY}"}
resp = requests.post(f"{BASE}/v1/videos", headers=headers, json={
    "model": "agnes-video-2.5-flash",
    "prompt": "A white fox walking in a misty bamboo grove at dawn",
    "width": 1152, "height": 768,   # 16:9
    "num_frames": 121,              # ~5s @24fps
    "frame_rate": 24,
})
resp.raise_for_status()
video_id = resp.json().get("video_id") or resp.json().get("task_id")

# Step 2 — poll the task until done
while True:
    r = requests.get(f"{BASE}/agnesapi", headers=headers,
                     params={"video_id": video_id}).json()
    if r["status"] == "completed":
        print("Video URL:", r["video_url"]); break
    if r["status"] == "failed":
        raise RuntimeError(r.get("error", "generation failed"))
    time.sleep(30)
```

## Sonuç

Agnes API, her geliştiriciye ücretsiz gerçek video üretimini eklemenizi sağlar. /v1/models'e bakın, /videos ya yükleyin, durumu izleyin. Yukarıdaki limitlerle hızlıca başlarsınız.

## Official Resources

- Official page: https://video.lichuanyang.top/tr/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top