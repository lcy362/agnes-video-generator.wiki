> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fa)

# ভিডিও জেনারেশন API: ফ্রি AI ভিডিও ও ইমেজ API

অনুরোধের দুই লাইনের সাথে পাঠ্যকে ভিডিওতে পরিণত করুন: টাস্ক জমা দিন → পোল স্ট্যাটাস → ভিডিওটি পুনরুদ্ধার করুন । বিনামূল্যে, কোন গ্রাফিক্স কার্ড প্রয়োজন, এবং বিকাশকারী বন্ধুত্বপূর্ণ.

Agnes ওপেন API (বেস URL হল https://apihub.agnes-ai.com), যা বিনামূল্যে ভিডিও এবং ছবি মডেলের জন্য একটি প্রোগ্রামিং ইন্টারফেস প্রদান করে । সাধারণ ব্যবহার হল: প্রথমে একটি টাস্ক তৈরি করতে পোস্ট করুন, তারপর এটি সম্পূর্ণ না হওয়া পর্যন্ত স্থিতি পোল করুন এবং অবশেষে প্রত্যাবর্তিত ভিডিও_ইউআরএল থেকে এটি ডাউনলোড করুন । সম্পূর্ণ বিয়ারার সার্টিফিকেশন, গতির সীমা প্রতি মিনিটে 16 বার, এবং যদি এটি 429 এ আঘাত করে, এটি স্বয়ংক্রিয়ভাবে সূচকীয়ভাবে পিছিয়ে যাবে এবং পুনরায় চেষ্টা করবে ।

> 📖 **Official page:** [ভিডিও জেনারেশন API: ফ্রি AI ভিডিও ও ইমেজ API](https://video.lichuanyang.top/bn/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/bn/api-docs

## API এন্ডপয়েন্ট

| Method | Endpoint | বর্ণনা |
| --- | --- | --- |
| POST | /v1/videos | ভিডিও টাস্ক তৈরি করে। model, prompt, width/height, num_frames, frame_rate। টাস্ক id দেয়। |
| GET | /agnesapi | video_id দিয়ে স্ট্যাটাস পায় status, progress ও video_url দেয়। |
| POST | /v1/images/generations | agnes-image-2.5-flash মডেল দিয়ে ইমেজ টাস্ক তৈরি করে। |
| GET | /v1/models | টেবল/ইমেজ/ভিডিও মডেলগুলোর তালিকা ও ids দেয়। |

## API ফিচার

- সম্পুর্ন ফ্রি, GPU লাগে না
- একটা কুঞ্জি টেবল/ইমেজ/ভিডিও সব মডেল
- প্রতি ~30 সেকেন্ডে poll (সর্বোচ্চ 15 মিনিট)
- বাংলা সহ অনেক ভাষার প্রম্পট
- রেজোল্যুশন/ফ্রেম/দৈর্ঘ্য বেছে নাও (720p পর্যন্ত)
- মিনিটে 15 অনুরোধ, অটো ব্যাকঅফ

## কুইক স্টার্ট উদাহরণ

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

## উপসংহার

Agnes API আপনার অ্যাপে বাস্তব ফ্রি ভিডিও জেনারেশন আনায়। /v1/models দেখুন, /videos জমা দিন, poll করুন। পুরোটা দিয়ে অতি দ্রুত শুরু করুন।

## Official Resources

- Official page: https://video.lichuanyang.top/bn/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top