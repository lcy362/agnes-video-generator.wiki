> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fa)

# API الفيديو: API مجاني لتوليد الفيديو والصور بالذكاء الاصطناعي

استخدم طلبًا مكونًا من سطرين لتحويل النص إلى فيديو: إرسال المهمة → حالة الاستطلاع → استرداد الفيديو. مجاني ، بدون بطاقة رسومات ، صديق للمطورين.

توفر واجهة برمجة تطبيقات Agnes المفتوحة (عنوان URL الأساسي هو https://apihub.agnes-ai.com) واجهة برمجة لنماذج الفيديو والصور المجانية. الاستخدام النموذجي هو: قم أولاً بإنشاء مهمة بواسطة POST ، ثم قم باستطلاع الحالة حتى اكتمالها ، وأخيرًا قم بتنزيلها إلى شريحة من video_url الذي تم إرجاعه. شهادة الحامل الكاملة ، الحد الأقصى للسرعة هو 16 مرة في الدقيقة ، وإذا وصلت إلى 429 ، فسوف تتراجع تلقائيًا بشكل كبير وتحاول مرة أخرى.

> 📖 **Official page:** [API الفيديو: API مجاني لتوليد الفيديو والصور بالذكاء الاصطناعي](https://video.lichuanyang.top/ar/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/ar/api-docs

## نقاط نهاية API

| Method | Endpoint | الوصف |
| --- | --- | --- |
| POST | /v1/videos | إنشاء مهمة توليد فيديو. Body: model (agnes-video-2.5-flash)، prompt، width/height، num_frames، frame_rate. يُرجع معرّف المهمة. |
| GET | /agnesapi | استطلاع المهمة عبر video_id؛ يُرجع status وprogress وتحذيرا video_url عند الانتهاء. |
| POST | /v1/images/generations | إنشاء مهمة صورة بنموذج agnes-image-2.5-flash مع prompt وsize. |
| GET | /v1/models | قائمة نماذج النص والصور والفيديو المتاحة مع معرّفاتها. |

## ميزات API

- مجاني تماماً وبلا GPU
- مفتاح واحد للنص والصورة والفيديو
- مهام غير متزامنة تُستعلم كل ~30 ثانية (حتى 15 دقيقة)
- دعم مطالبات متعددة اللغات
- دقة وعدد إطارات ومدة قابلة للاختيار حتى 720p
- حد ١٦ طلباً/الدقيقة مع تراجع تلقائي

## مثال بدء سريع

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

## الخلاصة

تتيح واجهة Agnes لأي مطوّر ربط توليد فيديو حقيقي مجاناً. راجع GET /v1/models ثم أرسل POST /v1/videos واستاطلاع النتيجة. مع القيود أعلاه يمكنك البدء بسرعة.

## Official Resources

- Official page: https://video.lichuanyang.top/ar/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top