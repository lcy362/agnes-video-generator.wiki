> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# ให้เอเจนต์ AI ดูแลโปรเจกต์นี้

ติดตั้งสกิลเดียว จากนั้นบอกผลลัพธ์ที่ต้องการได้เลย

สกิลนี้ทำงานได้ด้วยตัวเอง — ติดตั้งบริการ สร้างวิดีโอ และหาสาเหตุความล้มเหลวเอง โปรเจกต์นี้เป็นเพียงเอนจินที่มันขับเคลื่อน คุณไม่ต้อง clone ที่เก็บนี้หรือจำคำสั่งใด ๆ

> 📖 **Official page:** [ให้เอเจนต์ AI ดูแลโปรเจกต์นี้](https://video.lichuanyang.top/th/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/th/guides/agent-skills

## สิ่งที่มันทำ: หนึ่งวงจร

- ติดตั้ง: ตรวจสภาพแวดล้อม ขอความยินยอม ติดตั้งบริการลง `~/.agnes-video` เริ่มและตรวจสอบ
- สร้าง: เลือกไปป์ไลน์ รับคีย์ API อย่างปลอดภัย ส่งงานและรายงานความคืบหน้า
- ส่งมอบ: คัดลอกไฟล์ไปยังโฟลเดอร์ผลลัพธ์ และรายงานพาธ ความยาว และความละเอียด
- วินิจฉัย: เมื่อล้มเหลว ให้รวมหลักฐานและจำแนกว่าเป็นการตั้งค่า ความจุต้นทาง หรือข้อบกพร่องจริง
- แก้ไข: เมื่อคุณเห็นชอบ ให้แก้ข้อบกพร่องเล็ก ๆ รันการตรวจสอบก่อนส่ง และเปิด PR

## ติดตั้ง: สองคำสั่ง

**แนะนำ: ติดตั้งด้วย flint**

flint เป็นตัวจัดการสกิลแบบโลคอล-first โอเพนซอร์ส: ลงทะเบียนสกิลนี้ครั้งเดียวแล้วกระจายไปยังไดเรกทอรีเอเจนต์หรือโปรเจกต์ใดก็ได้ มันอ่านเฉพาะแหล่งโลคอลและไม่ clone แทนคุณ แหล่งที่ลงทะเบียนจึงเป็นไดเรกทอรีที่คุณ clone ไว้ข้างต้น ฟรีและโอเพนซอร์ส ยินดีรับดาว

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**เอเจนต์ติดตั้งบริการเอง**

สกิลจะติดตั้งและเริ่มบริการตามต้องการ จึงไม่ต้อง clone อะไรล่วงหน้า รันไทม์ การตั้งค่า และวิดีโอที่เสร็จแล้วอยู่ในรากข้อมูลเดียว และครั้งต่อไปจะไม่ติดตั้งอะไรเลย

**หรือ: คัดลอกเอง (ไม่ใช้ flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

สกิลเดียวกันนี้เป็นเพียงไดเรกทอรีธรรมดา: คัดลอกไปยัง .agents/skills/ ของโปรเจกต์ (เอเจนต์ที่อ่านไดเรกทอรีนั้นใช้ได้) แลกกับการต้องทำซ้ำทุกโปรเจกต์และทุกเอเจนต์ใหม่

## หลังติดตั้ง ให้สั่งเป็นผลลัพธ์

- งานของฉันล้มเหลว — หาสาเหตุและบอกว่าควรแก้หรือไม่
- วิดีโอครีเอทีฟออกมาไม่มีเสียง ฉันต้องการเสียงบรรยายและซับไทเทิล — ตั้งค่าแล้วรันให้
- เอางานที่เสร็จแล้วของฉันมา ปรับพรอมป์ตสตอรีบอร์ด แล้วสร้างใหม่เฉพาะส่วนที่ได้รับผลกระทบ

- [รีโปสกิล](https://github.com/lcy362/agnes-video-generator-skills)
- [คู่มือฉบับเต็ม (เอกสารในรีโป)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## จุดที่เอเจนต์ช่วยได้มากที่สุด: โหมดแมนนวล

โหมดแมนนวลหยุดไปป์ไลน์ที่จุดตรวจ: เอเจนต์อ่านแมนนิเฟสต์อาร์ติแฟกต์ แก้ไฟล์ตรงนั้น แสดงว่าขั้นตอนปลายน้ำใดจะรันใหม่ แล้วจึงอนุมัติ "ขัดเกลาเสียงบรรยาย" จึงกลายเป็นคำสั่งเดียว

- [คู่มือโหมดแมนนวล](https://video.lichuanyang.top/th/guides/manual-mode)

## เริ่มเลย

ไม่จำเป็นต้องมีเอเจนต์: Studio บนเว็บไม่ต้องติดตั้ง และเวอร์ชันโฮสต์เองมีความสามารถครบที่สุด

- [คู่มือโฮสต์เอง](https://video.lichuanyang.top/th/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/th/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/th/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top