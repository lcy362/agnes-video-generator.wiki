> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fa)

> ⚠️ **หน้านี้ถูกย้ายแล้ว เว็บไซต์อย่างเป็นทางการให้บริการเนื้อหานี้ที่:** [คู่มือ API โมเดล Agnes](https://video.lichuanyang.top/th/api-docs)。对应 wiki 页面：[[API-Docs.th]]。
> 🔗 **New official page:** https://video.lichuanyang.top/th/api-docs

# คู่มือ API โมเดล Agnes

เรียกใช้โมเดลวิดีโอ Agnes ผ่าน HTTP โดยตรง — ไม่ต้องใช้เครื่องมือบุคคลที่สาม พร้อมตัวอย่าง Python ครบถ้วน

## ข้อกำหนดเบื้องต้น

ก่อนเรียก API คุณต้องมี:

- คีย์ API Agnes ที่ถูกต้อง (รับจากแพลตฟอร์มคลาวด์ Agnes)
- ความรู้พื้นฐานคำขอ HTTP (มีตัวอย่าง Python ให้ ใช้ภาษใดก็ได้)

## API Endpoint

การยืนยันตัวตน — คำขอ API ทั้งหมดต้องมีการยืนยันตัวตน Bearer Token ในส่วนหัว:

## Request Body

ส่งคำขอ POST ด้วยพารามิเตอร์ JSON ต่อไปนี้:

| พารามิเตอร์ | ประเภท | จำเป็น | คำอธิบาย |
| --- | --- | --- | --- |
| string | string | ใช่ | ข้อความอธิบายวิดีโอ (อังกฤษหรือจีน) แนะนำ 20-200 ตัวอักษร |
| number | string | ไม่ | ระยะเวลาวิดีโอเป็นวินาที ค่าเริ่มต้น 5 ช่วง 3-30 |
| string | string | ไม่ | ความละเอียด: 720p / 1080p ค่าเริ่มต้น 1080p |
| string | string | ไม่ | สไตล์วิดีโอ: cinematic / anime / realistic / abstract |
| boolean | string | ไม่ | สร้างเสียงพากย์ AI ค่าเริ่มต้น false |
| string | string | ไม่ | ภาษาพากย์: zh / en / ja / ko เป็นต้น ต้องตั้งค่า narration=true |
| boolean | string | ไม่ | สร้างคำบรรยาย ค่าเริ่มต้น false |

## ตัวอย่าง Python ครบถ้วน

ตัวอย่าง Python ครบถ้วน — ส่งงาน สอบถามสถานะ รับวิดีโอ:

ไม่อยากเขียนโค้ด? — การเรียก API ทั้งหมดข้างต้น — การยืนยันตัวตน การประกอบพารามิเตอร์ การสอบถามสถานะ การลองผิดพลาดซ้ำ — Agnes Video Generator จัดการให้คุณทั้งหมด แค่เปิดเบราว์เซอร์ พิมพ์ไอเดียของคุณ แล้วสร้างวิดีโอด้วยคลิกเดียว มันเป็นวิธีที่ง่ายที่สุดในการใช้โมเดลวิดีโอ Agnes

## Official Resources

- Official page: https://video.lichuanyang.top/th/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top