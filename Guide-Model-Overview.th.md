> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.fa)

> ⚠️ **หน้านี้ถูกย้ายแล้ว เว็บไซต์อย่างเป็นทางการให้บริการเนื้อหานี้ที่:** [ภาพรวมโมเดลวิดีโอ Agnes AI](https://video.lichuanyang.top/th/api-docs)。对应 wiki 页面：[[API-Docs.th]]。
> 🔗 **New official page:** https://video.lichuanyang.top/th/api-docs

# ภาพรวมโมเดลวิดีโอ Agnes AI

ดูความสามารถทั้งหมดของโมเดลวิดีโอของ Agnes ในคราวเดียว: ตั้งแต่ฟังก์ชันหลักไปจนถึงวิวัฒนาการของเวอร์ชัน บทความนี้ก็เพียงพอแล้ว

## Agnes คืออะไร?

Agnes เป็นชุดโมเดล AI การสร้างวิดีโอฟรีและเปิดกว้างที่รองรับโหมดต่างๆ เช่น ข้อความเป็นวิดีโอและรูปภาพเป็นวิดีโอ โมเดลนี้อนุมานบนคลาวด์ และผู้ใช้สามารถรับวิดีโอ AI ระดับมืออาชีพได้โดยไม่ต้องใช้กราฟิกการ์ดประสิทธิภาพสูง Agnes ขับเคลื่อนโดยชุมชนโอเพ่นซอร์สและทำซ้ำอย่างต่อเนื่อง ตั้งแต่วิดีโอพื้นฐานของ Vincent ใน v1 ไปจนถึงการเล่าเรื่องฉากที่ซับซ้อนและการบรรยายหลายภาษาใน v3 ขอบเขตของความสามารถได้ขยายออกไป

## ความสามารถหลัก

- **ข้อความเป็นวิดีโอ** — ป้อนคำอธิบายข้อความแล้วโมเดลสร้างฉากวิดีโอที่สอดคล้อง รองรับ Prompt ภาษาจีนและอังกฤษ ปรับระยะเวลาได้ (3-30 วินาที) ความละเอียด (720p-1080p) และสไตล์ (ภาพยนตร์/อนิเมะ/สมจริง)
- **ภาพเป็นวิดีโอ** — อัปโหลดภาพเป็นเฟรมเริ่มต้นแล้วโมเดลสร้างวิดีโอจากเนื้อหาและสไตล์ของภาพ เหมาะสำหรับการสาธิตสินค้า แอนิเมชันโลโก้ และฉากที่ต้องการควบคุมเฟรมแรกอย่างแม่นยำ
- **เสียงพากย์ TTS AI** — สร้างเสียงพากย์บรรยายหลายภาษาให้วิดีโอของคุณโดยอัตโนมัติ รองรับ 22+ ภาษา รวมถึงจีน อังกฤษ ญี่ปุ่น เกาหลี และอื่น ๆ เสียงที่เป็นธรรมชาติโดยไม่มีค่าใช้จ่ายเพิ่ม
- **คำบรรยายอัตโนมัติ** — สร้างคำบรรยายที่ตรงกับเวลาอัตโนมัติตามภาษาพากย์ ปรับแต่งสไตล์และตำแหน่งคำบรรยายได้ รองรับการส่งออก SRT

## เวอร์ชันโมเดล

| เวอร์ชัน | วันที่เผยแพร่ | การปรับปรุงหลัก | สถานะ |
| --- | --- | --- | --- |
| Agnes v1 | Q1 2024 | ข้อความเป็นวิดีโอพื้นฐาน 3-10 วินาที สไตล์คงที่ | เก็บถาวร |
| Agnes v2 | Q3 2024 | เพิ่มภาพเป็นวิดีโอ รองรับหลายสไตล์ เลือกความละเอียดได้ | ใช้งานได้ |
| Agnes v3 | Q1 2025 | การเล่าเรื่องฉากซับซ้อน TTS หลายภาษา คำบรรยายอัตโนมัติ ขยายเป็น 30 วินาที | แนะนำ |

## วิธีเข้าถึง

คุณมีสามวิธีในการเรียกใช้โมเดล Agnes:

- REST API โดยตรง — ยืดหยุ่นที่สุด เหมาะสำหรับนักพัฒนาที่ผสานเข้ากับแอปพลิเคชันของตัวเอง
- เครื่องมือโอเพนซอร์ส Agnes Video Generator — GUI ไม่ต้องเขียนโค้ด สร้างด้วยคลิกเดียว
- แพลตฟอร์มคลาวด์ Agnes — อินเทอร์เฟซเว็บออนไลน์ สมัครแล้วเริ่มใช้ได้เลย

## Official Resources

- Official page: https://video.lichuanyang.top/th/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top