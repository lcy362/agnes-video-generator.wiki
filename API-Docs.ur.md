> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fa)

# ویڈیو API: بنیل better مفت ُAI ویڈیو اور امیری API

متن کو ویڈیو میں تبدیل کرنے کے لیے دو لائنوں کی درخواست کا استعمال کریں: ٹاسک جمع کروائیں → اسٹیٹس پول کریں → ویڈیو بازیافت کریں۔ مفت ، گرافکس کارڈ کی ضرورت نہیں ، اور ڈویلپر دوستانہ۔

Agnes اوپن API (بنیادی URL https://apihub.agnes-ai.com ہے) مفت ویڈیو اور تصویری ماڈلز کے لیے پروگرامنگ انٹرفیس فراہم کرتا ہے۔ عام استعمال یہ ہے: پہلے POST کے ذریعے ایک ٹاسک بنائیں ، پھر مکمل ہونے تک اسٹیٹس کو پول کریں ، اور آخر میں اسے واپس کیے گئے video_url سے ڈاؤن لوڈ کریں۔ مکمل بیئرر سرٹیفیکیشن ، رفتار کی حد 16 گنا فی منٹ ہے ، اور اگر یہ 429 کو مارتا ہے ، تو یہ خود بخود تیزی سے پیچھے ہٹ جائے گا اور دوبارہ کوشش کرے گا۔

> 📖 **Official page:** [ویڈیو API: بنیل better مفت ُAI ویڈیو اور امیری API](https://video.lichuanyang.top/ur/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/ur/api-docs

## API اینڈ پوائنٹس

| Method | Endpoint | تفصیل |
| --- | --- | --- |
| POST | /v1/videos | ویڈیو کا فعل بناتی ہے (model, prompt, width/height, num_frames, frame_rate)۔ |
| GET | /agnesapi | video_id سے فعل کا مقام: status, progress, video_url۔ |
| POST | /v1/images/generations | تصویر کا فعل بناتی ہے (agnes-image-2.5-flash)۔ |
| GET | /v1/models | دست میسر دست میسر (متن، تصویر، ویڈیو) ids کے ساتھ۔ |

## API فیچرز

- مکمل مفت، GPU نہ ہوگا
- ایک کلید لیے متن، تصویر، ویڈیو
- غیر ہمعالم کاموں کا ہر 30 سیکنڈ (15 منٹ تک)
- اردو سے لیکر دیگر کے بولیوں کے پرامنگ
- ریزولوشن/فیلیت/دورانیہ — 720p تک
- ۱۵ فی منٹ عام کار، اوٹو backoff

## فوری آغاز کی مثال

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

## نتیجہ

Agnes API سے آپ مفت درست AI ویڈیو جنریشن کو ویب میں لاتے ہیں۔ /v1/models پہلیایس، /videos بھیفھیے، اور نا تحقیق،۔ مذکورہ حدود کے ساتھ جلد شروعات کریں۔

## Official Resources

- Official page: https://video.lichuanyang.top/ur/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top