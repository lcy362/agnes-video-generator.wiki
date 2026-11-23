> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fa)

# API ویدیو: تولید رایگان ویدیو و تصویر با هوش مصنوعی

از یک درخواست دو خطی برای تبدیل متن به ویدیو استفاده کنید: ارسال کار → وضعیت نظرسنجی → بازیابی ویدیو. رایگان ، بدون کارت گرافیک و سازگار با توسعه دهنده.

API باز Agnes (URL پایه https://apihub.agnes-ai.com است) یک رابط برنامه نویسی برای مدل های ویدئویی و تصویری رایگان فراهم می کند. استفاده معمولی این است: ابتدا یک کار را با POST ایجاد کنید ، سپس وضعیت را تا تکمیل نظرسنجی کنید و در نهایت آن را از video_url برگشتی دانلود کنید. گواهینامه کامل حامل ، محدودیت سرعت 16 بار در دقیقه ، اگر به 429 برسد ، به طور خودکار به صورت تصاعدی عقب نشینی می کند و دوباره تلاش می کند.

> 📖 **Official page:** [API ویدیو: تولید رایگان ویدیو و تصویر با هوش مصنوعی](https://video.lichuanyang.top/fa/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/fa/api-docs

## نقاط پایانی API

| Method | Endpoint | توضیحات |
| --- | --- | --- |
| POST | /v1/videos | ورود تولد ویدیو ایجاد می‌کند. Body: model، prompt، width/height، num_frames و frame_rate. |
| GET | /agnesapi | وضعیت را با video_id می‌پرسید؛ status، progress و video_url نهایی را می‌دهد. |
| POST | /v1/images/generations | ورود تولد تصویر با agnes-image-2.5-flash، prompt و size. |
| GET | /v1/models | فهرست مدل‌های متن، تصویر و ویدیو با شناسه‌های آن‌ها. |

## امکانات API

- کاملاً رایگان، بدون GPU
- یک کلید برای متن، تصویر و ویدیو
- کارهای غیرزام با poll هر ~۳۰ ثانیه (تا ۱۵ دقیقه)
- پرامپت به فارسی و ده‌ها زبان دیگر
- قابلیت انتخاب کیفیت و طول تا 720p
- حد ۱۵ درخواست/دقیقه با backoff خودکار

## مثال شروع سریع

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

## جمع‌بندی

API Agnes شما را به تولد ویدیو واقعی و رایگان متصل می‌کند. GET /v1/models را ببینید، POST /v1/videos را ارسال و نتیجه را بگیرید. با نظر عمومی بالا سریع شروع کنید.

## Official Resources

- Official page: https://video.lichuanyang.top/fa/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top