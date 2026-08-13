> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fa)

# คู่มือ Self-Hosting — รันเครื่องมือสร้างวิดีโอ AI ฟรี 4 วิธี

รัน Agnes Video Generator บนคอมพิวเตอร์หรือเซิร์ฟเวอร์ของคุณเอง: manual, Docker, npm หรือ AI Agent — เลือกวิธีใดก็ได้ ฟรี 100% ไม่ต้องใช้ GPU

> 📖 **Official page:** [คู่มือ Self-Hosting — รันเครื่องมือสร้างวิดีโอ AI ฟรี 4 วิธี](https://video.lichuanyang.top/th/guides/self-hosting)
> 🔗 **原文链接：** https://video.lichuanyang.top/th/guides/self-hosting

## ข้อกำหนดสภาพแวดล้อม

ตรวจสอบว่าเครื่องของคุณตรงตามข้อกำหนดเหล่านี้ก่อนติดตั้ง (ข้ามได้ถ้าเลือก Docker — ภาพบรรจุทุกอย่างไว้แล้ว):

- Python 3.10+ (จำเป็นสำหรับวิธี manual และ npm)
- ffmpeg (เฉพาะวิธี manual; Docker และ npm บรรจุไว้ให้)
- Node.js 18+ (เฉพาะวิธี npm)
- Git (สำหรับ clone ที่เก็บ)
- ไม่ต้องใช้ GPU ไม่ต้องใช้ RAM เยอะ — การคำนวณ AI ทั้งหมดเกิดขึ้นบนคลาวด์ แล็ปท็อปธรรมดาก็พอ

## สี่วิธีติดตั้ง

เลือกวิธีใดก็ได้แล้วบริการเริ่มทำงาน เปิด http://localhost:8765 ในเบราว์เซอร์

### วิธี A: การติดตั้งแบบ manual (start.sh)

วิธีดั้งเดิมที่สุด — ดีถ้าคุณอยากเห็นทุกขั้นตอนว่าเกิดอะไรขึ้น

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
./start.sh
```

สคริปต์สร้าง virtual environment ติดตั้ง dependencies และเปิดเบราว์เซอร์อัตโนมัติ การเริ่มด้วยมือ: python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python server.py

### วิธี B: การติดตั้ง Docker

ไม่ต้องติดตั้ง Python หรือ ffmpeg — คำสั่งเดียวเริ่มทำงาน ภาพถูกเผยแพร่ทั้ง GHCR และ Docker Hub สำหรับ linux/amd64 และ linux/arm64

```bash
docker run -d -p 8765:8765 \
  -e AGNES_API_KEY=<your-api-key> \
  -v ~/agnes-data/working:/app/.working_dir \
  -v ~/agnes-data/config:/app/.agnes_config \
  ghcr.io/lcy362/free-short-video:latest
```

ผู้ใช้ Docker Hub: เปลี่ยนชื่อภาพเป็น lcy362/free-short-video:latest ต้อง mount ไดเรกทอรีข้อมูลทั้งสองเสมอ ไม่เช่นนั้นวิดีโอและการตั้งค่าของคุณจะหายเมื่อสร้างคอนเทนเนอร์ใหม่ ใน PowerShell ให้แทนเครื่องหมายต่อบรรทัด \ ด้วย backtick `

### วิธี C: การติดตั้ง npm (CLI)

คำสั่งเดียวเริ่มบริการทั้งหมด — ไม่ต้อง clone ไม่ต้องตั้งค่าสภาพแวดล้อมด้วยมือ ffmpeg บรรจุมาให้อัตโนมัติ

```bash
npx free-short-video
# หรือติดตั้งแบบ global แล้วรัน: free-short-video (ชื่อย่อ: fsv)
AGNES_API_KEY=<your-api-key> npx free-short-video
```

ตัวเลือก: --port <n> เพื่อเปลี่ยนพอร์ต --host 0.0.0.0 สำหรับเข้าถึงผ่าน LAN --no-open เพื่อข้ามการเปิดเบราว์เซอร์อัตโนมัติ การรันครั้งแรกสร้าง virtual environment และติดตั้ง dependencies อัตโนมัติ

### วิธี D: การติดตั้งโดย AI Agent

โปรเจกต์ถูกออกแบบมาสำหรับผู้ช่วยเขียนโค้ด AI — ให้ Agent จัดการการติดตั้งให้คุณ

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
# จากนั้นบอก AI agent ของคุณ:
"อ่าน AGENTS.md ของโปรเจกต์นี้ ติดตั้ง dependencies ตั้งค่าคีย์ API และเริ่มบริการ"
```

โปรเจกต์มาพร้อมคู่มือการติดตั้ง AGENTS.md พร้อมเช็กลิสต์การตรวจสอบสี่ชั้นที่ Agent ต้องรันและรายงาน

## วิธีตรวจสอบการติดตั้ง

- เบราว์เซอร์เปิด (หรือคุณเข้า) http://localhost:8765 — การเห็นอินเทอร์เฟซ Agnes Video Generator หมายถึงสำเร็จ
- วางคีย์ API ฟรีของคุณที่ด้านบนของหน้าและเริ่มสร้าง
- เวลาอ้างอิง: วิดีโอแบบง่าย ≈ 1-3 นาที วิดีโอครีเอทีฟยาว (5 ฉาก) ≈ 10-20 นาที

## เคล็ดลับการใช้งาน

- ดำเนินการต่อ: หลังถูกขัดจังหวะ รีสตาร์ทบริการแล้วคลิก 'ดำเนินการต่อ' บนงานที่ยังไม่เสร็จในรายการงาน
- ไดเรกทอรีผลลัพธ์: ไฟล์ทั้งหมดอยู่ใน .working_dir/{timestamp}_{task_id}/; final_video.mp4 คือวิดีโอสุดท้าย (พร้อมเสียงพากย์และคำบรรยาย)
- พอร์ตไม่ว่าง: ถ้าพอร์ต 8765 ถูกใช้ ให้รัน lsof -ti:8765 | xargs kill บน macOS/Linux บน Windows ใช้ netstat -ano | findstr :8765 เพื่อหา PID แล้ว taskkill
- มีการจำกัดอัตรา 16 ครั้งต่อนาทีสำหรับการเรียก API — มันทำให้บริการยังฟรีอยู่ ไม่ใช่คอมพิวเตอร์ของคุณช้า

## ไม่อยากติดตั้ง?

เปิดเว็บไซต์อย่างเป็นทางการแล้วลองออนไลน์ฟรี — ไม่ต้องติดตั้ง

[ลองออนไลน์ →](https://video.lichuanyang.top)

## Official Resources

- Official page: https://video.lichuanyang.top/th/guides/self-hosting
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top