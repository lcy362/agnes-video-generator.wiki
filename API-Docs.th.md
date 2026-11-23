> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fa)

# API สร้างวิดีโอ: ฟรี ใช้สร้างวิดีโอและรูปภาพ เครือข่ายสองติด

เปลี่ยนข้อความเป็นวิดีโอด้วยคำขอสองบรรทัด: ส่งงาน → สำรวจสถานะ → ดึงวิดีโอ ฟรี ไม่ต้องใช้การ์ดจอ เป็นมิตรกับนักพัฒนา

API แบบเปิดของ Agnes (URL ฐานคือ https://apihub.agnes-ai.com) ซึ่งมีอินเทอร์เฟซการเขียนโปรแกรมสำหรับโมเดลวิดีโอและรูปภาพฟรี การใช้งานทั่วไปคือ: สร้างงานโดย POST ก่อน จากนั้นสำรวจสถานะจนกว่าจะเสร็จสมบูรณ์ และสุดท้ายดาวน์โหลดเป็นชิ้นจาก video_url ที่ส่งคืน การรับรอง Bearer เต็มรูปแบบ ขีดจำกัดความเร็วคือ 16 ครั้งต่อนาที หากคุณไปถึง 429 คุณจะถอยแบบเอ็กซ์โปเนนเชียลและลองอีกครั้งโดยอัตโนมัติ

> 📖 **Official page:** [API สร้างวิดีโอ: ฟรี ใช้สร้างวิดีโอและรูปภาพ เครือข่ายสองติด](https://video.lichuanyang.top/th/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/th/api-docs

## API Endpoint

| Method | Endpoint | คำอธิบาย |
| --- | --- | --- |
| POST | /v1/videos | สร้างงานวิดีโอ (model, prompt, width/height, num_frames, frame_rate). |
| GET | /agnesapi | ตรวจสถานะด้วย video_id ส่งกลับ status, progress, video_url |
| POST | /v1/images/generations | สร้างงานรูปด้วย agnes-image-2.5-flash |
| GET | /v1/models | รายการโมเดลข้อความ/วิดีโอ/วิดีโอ พร้อม id |

## ฟีเจอร์ API

- ฟรีเต็มรูปแบบ เจอ GPU ไม่ต้อง
- คีย์เดียวสำหรับข้อความ รูป และวิดีโอ
- งาน async ตรวจทุก ~30 วิ (สูงสุด 15 นาที)
- พรอมพต์ภาษาไทยและอื่นๆ
- เลือความละเอียด เฟรมและเวลาถึง 720p
- จำกัด 15 ครั้ง/นาที พร้อม backoff

## ตัวอย่างเริ่มต้นด่วน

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

## บทสรุป

API Agnes ช่วยเปิดใช้งานการสร้างวิดีโอจริงฟรีได้ทุกประเภท ลองดู /v1/models แล้วส่ง /videos ตรวจผล. รีวิวก Limit ได้ทันที

## Official Resources

- Official page: https://video.lichuanyang.top/th/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top