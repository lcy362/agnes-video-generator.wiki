> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fa)

# การเขียน Prompt ห้าโหมด

ข้อความเป็นวิดีโอ วิดีโอยาวสร้างสรรค์ วิดีโอต้นฉบับ วิดีโอโคลงกลอน ผู้ประกาศดิจิทัล — วิธีเขียนแต่ละโหมด

ก่อนที่จะเขียนคำพรอมต์ ให้คิดให้ชัดเจนว่าคุณต้องการใช้โหมดใด: วิดีโอ Vincent (คำอธิบายย่อหน้าเดียว คุณสามารถแนบรูปภาพอ้างอิงเพื่อล็อคเนื้อหาได้) วิดีโอยาวที่สร้างสรรค์ (รายการฉากเนื้อเรื่อง) วิดีโอยาวต้นฉบับ (ต้นฉบับทั้งหมด แยกย่อหน้าโดยอัตโนมัติ) วิดีโอบทกวี (แยกบทกวีต้นฉบับทีละประโยคเพื่อสร้างภาพ) หรือการออกอากาศประชากรดิจิทัล (ดูต้นฉบับการออกอากาศด้วยวาจา การพากย์และคำบรรยายจะถูกสร้างขึ้นโดยอัตโนมัติ ดูรายละเอียดที่ "คำบรรยายและคำบรรยาย") รูปแบบการเขียนทั้งห้ารูปแบบแต่ละรูปแบบมีจุดเน้นของตัวเอง ดังนั้นเราจะแยกออกจากกันทีละวิธีด้านล่าง โหมดทั้งหมดอยู่ภายใต้ข้อจำกัดชุดเดียวกัน: ประมาณ 16 คำขอ/นาที สูงสุด 720p สูงสุด 4–12 วินาทีสำหรับเลนส์เดียว

> 📖 **Official page:** [การเขียน Prompt ห้าโหมด](https://video.lichuanyang.top/th/guides/prompt-tips)
> 🔗 **原文链接：** https://video.lichuanyang.top/th/guides/prompt-tips

## ห้าโหมด ห้าวิธีเขียน

แต่ละโหมดให้ความสำคัญกับจุดต่างกันเล็กน้อย

| Mode | What to write | Try an example |
| --- | --- | --- |
| ข้อความเป็นวิดีโอ (หนึ่งย่อหน้า) | หนึ่งย่อหน้าบอกภาพโดยตรง: ตัวแบบ การเคลื่อนไหว ฉาก แสง เขียนเหมือนบรรยายภาพที่วาดได้จริง เพื่อล็อกตัวแบบสามารถแนบภาพอ้างอิงได้ (ภาพเป็นวิดีโอ) | ตัวอย่าง: วิดีโอข้อความง่าย |
| วิดีโอยาวสร้างสรรค์ (หลายฉาก) | ให้เรื่องย่อหนึ่งบรรทัด + รายการฉากแต่ละฉาก: เวลา สถานที่ ตัวละคร การกระทำ บรรยากาศ โมเดลสร้างทีละฉากแล้วนำมาเรียง | ตัวอย่าง: วิดีโอสร้างสรรค์ยาว |
| วิดีโอต้นฉบับ (ยาว) | วางบทความหรือต้นฉบับทั้งเรื่อง: AI แบ่งตามเวลาในการอ่าน สร้างภาพในแต่ละส่วน จากนั้นเพิ่มเสียงพากย์และซับไตเติลแบบเดียวกันก่อนนำมาต่อ เหมาะกับวิดีโออธิบายและเนื้อหาคอร์ส | ตัวอย่าง: วิดีโอต้นฉบับ |
| วิดีโอโคลงกลอน | ป้อนบทกวี AI แบ่งเป็นบรรทัด ๆ บรรทัดเดิมถูกอ่านและใส่ซับไตเติล ภาพถูกสร้างตามความหมายของแต่ละบรรทัด แล้วต่อเป็นวิดีโอสั้นอารมณ์ดี เหมาะกับบทกวีคลาสสิกและแอนิเมชันแนวบรรยากาศ | ตัวอย่าง: วิดีโอโคลงกลอน |
| ผู้ประกาศดิจิทัล | ภาพอ้างอิง + บทอ่าน หน้าตาเป็นเรื่องของภาพ น้ำเสียงเป็นเรื่องของบท เสียงพากย์และซับไตเติลอัตโนมัติ เหมาะกับบรรยาย สอน แนะนำสินค้า | ตัวอย่าง: ผู้ประกาศ |

## หลักการเขียนทั่วไป

**เขียนอย่างเป็นรูปธรรม**

แปลงคำนามธรรมให้เป็นภาพที่วาดได้ ไม่ใช่ «สาวสวย» แต่ใช้ «สาวชุดแดงหมุนตัวบนชานชาลาฝนตก»

**หนึ่งประโยคหนึ่งฉาก**

แบ่งฉากและจังหวะด้วยมหัพภาค หนึ่งประโยคหนึ่งการกระทำ อย่ายัดหลายเรื่องลงในประโยคเดียว

**ระบุแสงและกล้อง**

เขียนทิศแสง คอนทราสต์ ความชัดลึก มุมกล้อง เช่น แสงอบอุ่น ความชัดลึกตื้น กล้องถือมือ แสงถูกต้องทำให้คุณภาพดีขึ้นทันที

**ยึดสไตล์ไว้ในประโยคแรก**

เปิดด้วยหนึ่งประโยคที่ตรึงสไตล์ทั้งเรื่อง เช่น neon cyberpunk หรือภาพหมึก ถ้าสไตล์นิ่งทุกฉากก็เป็นชุดเดียวกัน

## ข้อผิดพลาดที่พบบ่อย

- **ยัดหลายฉากในหนึ่งบรรทัด** — «ระเบิด+ไล่+รัก» ยัดรวมในหนึ่งประโยค โมเดลชอบสุ่มไปเองแล้วภาพสั่น เขียนครั้งละหนึ่งฉาก
- **ใช้คำคุณศัพท์ลอย ๆ** — «สวย สุดยอด» เป็นคำชม ไม่ใช่คำสั่ง แปลเป็นแสง องค์ประกอบ การเคลื่อนไหว และเฟรม
- **ลืมความสม่ำเสมอของตัวแบบ** — หน้าตาเปลี่ยนทุกฉากเพราะไม่ได้ยึดตัวแบบให้ชัด ใช้ภาพอ้างอิงหรือบรรยายลักษณะซ้ำกัน

## ลองใน Demo

เขียนหนึ่ง Prompt ตามเคล็ดลับแล้ววางใน Demo ฟรี ได้ผลเร็ว

- [เว็บเวอร์ชัน](https://video.lichuanyang.top/th/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/th/guides/prompt-tips
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top