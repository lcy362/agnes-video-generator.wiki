> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fa)

# เสียงบรรยายและคำบรรยาย: การเพิ่มเสียงลงในวิดีโอ AI

โหมดผู้บรรยายมีเสียง TTS และการซิงค์ปากในตัว ส่วนวิดีโอจากข้อความทั่วไปต้องเพิ่มเสียงบรรยายและคำบรรยายด้วยตัวเอง

คำถามยอดนิยมสำหรับผู้เริ่มต้น: วิดีโอที่ AI สร้างมาพร้อมเสียงบรรยายหรือไม่? ต้องเพิ่มคำบรรยายเองไหม? คำตอบขึ้นอยู่กับโหมดการสร้างที่ใช้ โหมดผู้บรรยายจะสร้างเสียงและการซิงค์ปากโดยอัตโนมัติภายในโมเดล ขณะที่วิดีโอจากข้อความทั่วไปให้แค่ภาพเท่านั้น — ไม่มีเสียงบรรยาย ไม่มีคำบรรยาย คู่มือนี้จะอธิบายทั้งสองกรณีและตำแหน่งที่ควรเพิ่มคำบรรยาย

> 📖 **Official page:** [เสียงบรรยายและคำบรรยาย: การเพิ่มเสียงลงในวิดีโอ AI](https://video.lichuanyang.top/th/guides/narration-subtitles)
> 🔗 **原文链接：** https://video.lichuanyang.top/th/guides/narration-subtitles

## โหมดผู้บรรยาย: รูปอ้างอิงภาพเดียวก็สร้างวิดีโอผู้บรรยายมีเสียงได้

โหมดผู้บรรยายต้องใช้รูปอ้างอิงบุคคลดิจิทัลเพียงหนึ่งภาพ ก็สร้างวิดีโอคนพูดหนึ่งคนได้ เสียงบรรยายสร้างโดยอัตโนมัติจาก TTS ในตัว และการซิงค์ปากจัดการภายในโมเดล — ไม่ต้องอัดเสียงเพิ่มหรือจัดเรียงด้วยมือ หมายเหตุ: ฉากหลายตัวละครและคลังการเคลื่อนไหวขั้นสูงมีอยู่ในแพลตฟอร์มภายนอก เช่น HeyGen, Synthesia หรือ D-ID และไม่รวมอยู่ในโหมดผู้บรรยายที่นี่

> 💡 เคล็ดลับ: รูปผู้บรรยายหนึ่งภาพบวก TTS ในตัวก็เพียงพอ — ไม่ต้องใช้เครื่องมือเสียงเพิ่มเติม

## วิดีโอจากข้อความทั่วไป: ไม่มีเสียงบรรยายโดยค่าเริ่มต้น

หากแปลงพรอมต์ข้อความเป็นวิดีโออย่างเดียวและไม่มีใครพูดในเฟรม ผลลัพธ์จะไม่มีเสียงอัตโนมัติหรือคำบรรยาย คุณจะได้ภาพสะอาด ๆ และจัดการเสียงบรรยายกับคำบรรยายเองในเครื่องมือตัดต่อ โปรดสังเกตข้อจำกัดการสร้าง: สูงสุด 4–12 วินาทีต่อคลิป ความละเอียด 720p และจำกัดอัตรา 16 คำขอต่อนาที

## เพิ่มคำบรรยายอย่างไร?

คลิปวิดีโอจากข้อความทั่วไปไม่มีคำบรรยาย: ให้เพิ่มคำบรรยายหลังส่งออกโดยใช้ตัวแก้ไข เช่น CapCut, Premiere หรือใกล้เคียง หากต้องการคำบรรยายติดมาในตัว ให้เปลี่ยนไปใช้โหมดผู้บรรยาย — วิดีโอจากโหมดนี้มีคำบรรยายซิงค์กับเสียงบรรยาย

## ลองเล่นในเดโมเลย

ทั้ง Demo และ Studio ออนไลน์มีทางเข้าโหมดผู้บรรยาย และ /api-docs เปิด API เต็มรูปแบบ สร้างวิดีโอผู้บรรยายมีเสียงจากภาพเดียวได้ทันที

- [เว็บเวอร์ชัน](https://video.lichuanyang.top/th/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/th/guides/narration-subtitles
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top