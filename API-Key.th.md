> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# รับคีย์ API Agnes AI ฟรี — คู่มือฉบับสมบูรณ์

ทุกความสามารถ AI ของ Agnes Video Generator ขับเคลื่อนโดย Agnes API ฟรี สมัครใน 3 นาที ตั้งค่าได้ 3 วิธี เริ่มสร้างวิดีโอ AI ด้วยต้นทุนเป็นศูนย์

> 📖 **Official page:** [รับคีย์ API Agnes AI ฟรี — คู่มือฉบับสมบูรณ์](https://video.lichuanyang.top/th/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/th/guides/api-key

## วิธีรับคีย์

1. **เปิดหน้าสมัครสมาชิก**

ไปที่ platform.agnes-ai.com แล้วสมัครด้วยอีเมลของคุณ — ฟรี 100% ไม่ต้องใช้บัตรเครดิต
2. **เปิดการจัดการคีย์**

หลังเข้าสู่ระบบ หา "API Key" หรือ "Key Management" ในคอนโซล
3. **สร้างและคัดลอกคีย์ของคุณ**

คลิกสร้าง แล้วคัดลอกคีย์ API ของคุณ — สตริงตัวอักษรและตัวเลขยาว ๆ เก็บไว้ในที่ปลอดภัย
4. **เริ่มใช้ฟรีได้เลย**

วางคีย์ใน Web UI หรือตั้งเป็นตัวแปรสภาพแวดล้อม แล้วเริ่มสร้างวิดีโอฟรีได้โดยไม่มีขีดจำกัด (สูงสุด 16 คำขอ API ต่อนาที)

## สามวิธีในการตั้งค่า

เลือกวิธีใดก็ได้ — ผู้เริ่มต้นควรเริ่มด้วยวิธี 1

### วิธี 1: วางใน Web UI (แนะนำสำหรับผู้เริ่มต้น)

หลังบริการเริ่ม เปิด http://localhost:8765 วางคีย์ในช่องอินพุตที่ด้านบนของหน้าแล้วบันทึก — มีผลทันที


### วิธี 2: ตัวแปรสภาพแวดล้อม AGNES_API_KEY

ดีที่สุดสำหรับ Docker และการติดตั้งบนเซิร์ฟเวอร์ — คีย์ไม่ปรากฏใน UI เลย

```bash
export AGNES_API_KEY="your-api-key"
# หรือเติมหน้าคำสั่งเริ่ม:
AGNES_API_KEY=your-api-key ./start.sh
```

### วิธี 3: ตั้งค่าผ่าน API

เทียบเท่ากับการกรอกใน Web UI — เหมาะสำหรับการตั้งค่าด้วยสคริปต์

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## วิธีตรวจสอบว่าคีย์ใช้ได้

- บันทึกแล้วเริ่มสร้าง — ถ้าคีย์ผิด การสร้างจะคืนข้อผิดพลาด 401
- อย่าคัดลอกช่องว่างเกินรอบคีย์ ช่องว่างที่หลุดไปเพียงหนึ่งตัวจะทำให้การยืนยันตัวตนพัง

## สถานที่ที่คุณใช้คีย์ได้

- Demo ออนไลน์ของเว็บไซต์อย่างเป็นทางการ (ไม่ต้องติดตั้ง — วางคีย์แล้วใช้ได้เลย)
- Agnes Video Generator ที่ติดตั้งในเครื่อง (ดูคู่มือ self-hosting)
- Studio บนเว็บ (ประกอบฉากในเบราว์เซอร์ของคุณ)
- การเรียก Agnes API โดยตรง (ดูเอกสาร API และคู่มือการเรียก)

## เสร็จใน 3 นาที — เริ่มสร้างได้เลย

วิธีที่เร็วที่สุดในการลองเมื่อได้คีย์แล้วคือ Demo ออนไลน์อย่างเป็นทางการ — ไม่ต้องติดตั้งซอฟต์แวร์

[เปิด Demo ออนไลน์ →](https://video.lichuanyang.top/th/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/th/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top