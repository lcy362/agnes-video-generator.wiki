> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fa)

# वीडियो जनरेशन API: मुफ्त AI वीडियो व इमेज API

दो लाइन रिक्वेस्ट से टेक्स्ट को वीडियो में बदलें: टास्क सबमिट करें → स्टेटस पोल करें → वीडियो लें। मुफ़्त, GPU नहीं चाहिए, डेवलपर-फ्रेंडली।

Agnes ओपन API (Base URL है https://apihub.agnes-ai.com) मुफ़्त वीडियो और इमेज मॉडल तक प्रोग्रामेटिक एक्सेस देता है। सामान्य इस्तेमाल: पहले POST से टास्क बनाएँ, फिर स्टेटस पोल करें जब तक पूरा न हो, आखिर में लौटाए गए video_url से वीडियो डाउनलोड करें। पूरे रास्ते Bearer ऑथेंटिकेशन, लिमिट 16 रिक्वेस्ट प्रति मिनट, 429 आने पर अपने आप एक्सपोनेंशियल बैकऑफ़ और रीट्राय।

> 📖 **Official page:** [वीडियो जनरेशन API: मुफ्त AI वीडियो व इमेज API](https://video.lichuanyang.top/hi/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/hi/api-docs

## API एंडपॉइंट

| Method | Endpoint | विवरण |
| --- | --- | --- |
| POST | /v1/videos | वीडियो टास्क बनाता है। Body: model (agnes-video-2.5-flash), prompt, width/height, num_frames, frame_rate। टास्क id लौटाता है। |
| GET | /agnesapi | video_id से टास्क पोल करता है — status (pending/completed/failed), progress, समाप्त होने पर video_url। |
| POST | /v1/images/generations | agnes-image-2.5-flash मॉडल व prompt व size से इमेज टास्क बनाता है। |
| GET | /v1/models | उपलब्ध टेक्स्ट, इमेज व वीडियो मॉडल व उनके ids की सूची। |

## API फ़ीचर्स

- पूर्णतया मुफ्त, GPU की आवश्यकता नहीं
- टेक्स्ट, इमेज व वीडियो सभी एक कुंजी से
- उत्तरगत कार्य हर ~30 सेकंड में पोल (अधिकतम 15 मिनट)
- हिंदी समेत कई भाषाओं के प्रॉम्प्ट
- रेज़ोल्यूशन, फ्रेम और अवधि चुनने योग्य (720p तक)
- प्रति मिनट 16 अनुरोध और ऑटो बैकऑफ़

## त्वरित शुरुआत का उदाहरण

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

## निष्कर्ष

Agnes API किसी भी डेवलपर को असली AI वीडियो जनरेशन मुफ्त में जोड़ने देता है। GET /v1/models देखें, POST /v1/videos भेजें, फिर पोल करके वीडियो लें। ऊपर की सीमाओं के साथ जल्दी शुरुआत करें।

## Official Resources

- Official page: https://video.lichuanyang.top/hi/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top