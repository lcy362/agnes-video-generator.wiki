> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# ให้เอเจนต์ AI ดูแลโปรเจกต์นี้

จาก "ให้เอเจนต์อ่านโปรเจกต์" ถึง "ชุดสกิลเดียวในทุกเอเจนต์" — สามระดับ

โปรเจกต์นี้มี AGENTS.md ที่เขียนไว้สำหรับผู้ช่วยเขียนโค้ด AI: อ่านเอกสารเดียวนี้แล้วเอเจนต์ติดตั้งโปรเจกต์ สร้างวิดีโอ และหาสาเหตุที่รันไม่สำเร็จได้ อยากข้ามขั้น "เรียนรู้ก่อน" ก็ติดตั้งชุดสกิล สลับใช้หลายเอเจนต์ก็มีระดับที่สาม

> 📖 **Official page:** [ให้เอเจนต์ AI ดูแลโปรเจกต์นี้](https://video.lichuanyang.top/th/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/th/guides/agent-skills

## สามระดับการเชื่อมต่อ

### 1. ระดับ 1: ชี้เอเจนต์มาที่รีโปนี้

รีโปมี AGENTS.md ซึ่งรวมข้อกำหนดสภาพแวดล้อม เช็กลิสต์ตรวจสอบการติดตั้งสี่ชั้น และข้อตกลงร่วม (คำนำหน้าล็อก โมเดลลองใหม่ กฎ i18n) โคลนแล้วส่งประโยคด้านล่างให้เอเจนต์

> อ่าน AGENTS.md ในโปรเจกต์นี้ ติดตั้ง Dependency ตั้งค่าคีย์ API แล้วสตาร์ตเซิร์ฟเวอร์

> รันการตรวจสอบการติดตั้ง

ข้อจำกัด: AGENTS.md อยู่ในรีโป เอเจนต์จึงต้องอ่านได้ และเอกสารนี้ครอบคลุมทั้งการแก้โค้ดและการใช้งาน

### 2. ระดับ 2: ติดตั้งชุดสกิล

ชุดสกิลรวบงานประจำวันเป็นสามสกิลพร้อมใช้ เอเจนต์จึงไม่ต้องทำความเข้าใจโปรเจกต์เอง มีเพียงเอกสารและสคริปต์เล็ก ๆ ไม่มีโค้ดของเซิร์ฟวิซ และไม่มีคีย์ใดผ่านเข้าไป

**สามสกิล**

- การใช้งาน: ติดตั้ง เลือกโหมด ส่งและติดตามงาน แก้ไขอาร์ติแฟกต์ที่จุดตรวจของโหมดแมนนวล
- แก้ปัญหา: หาสาเหตุที่แท้จริงของความล้มเหลว และว่าควรแก้หรือไม่
- มีส่วนร่วม: แก้โค้ดและทำให้ PR ผ่าน CI

**แนะนำ: ติดตั้งด้วย flint**

flint เป็นตัวจัดการสกิลแบบโอเพนซอร์สที่เน้นการทำงานในเครื่อง: เก็บสกิลไว้ที่เดียว ลงทะเบียนครั้งเดียว แล้วกระจายไปยังไดเรกทอรีของเอเจนต์หรือโปรเจกต์ใดก็ได้ มันอ่านเฉพาะซอร์สในเครื่องและไม่ clone ให้คุณ — ซอร์สที่ต้องลงทะเบียนคือไดเรกทอรีที่ clone ไว้ด้านบน ฟรีและโอเพนซอร์ส ฝากกด Star ด้วย

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory
```

**หรือ: คัดลอกเอง (ไม่ใช้ flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

สกิลเดียวกันเป็นเพียงไดเรกทอรีธรรมดา — คัดลอกไปที่ .agents/skills/ ของโปรเจกต์ (เอเจนต์ใดก็ได้ที่อ่านไดเรกทอรีนั้น) ข้อแลกเปลี่ยน: ต้องทำซ้ำทุกโปรเจกต์และทุกเอเจนต์ใหม่

**หลังติดตั้ง ให้สั่งเป็นผลลัพธ์**

- งานของฉันล้มเหลว — หาสาเหตุและบอกว่าควรแก้หรือไม่
- วิดีโอครีเอทีฟออกมาไม่มีเสียง ฉันต้องการเสียงบรรยายและซับไทเทิล — ตั้งค่าแล้วรันให้
- เอางานที่เสร็จแล้วของฉันมา ปรับพรอมป์ตสตอรีบอร์ด แล้วสร้างใหม่เฉพาะส่วนที่ได้รับผลกระทบ

- [รีโปสกิล](https://github.com/lcy362/agnes-video-generator-skills)
- [คู่มือฉบับเต็ม (เอกสารในรีโป)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### 3. ระดับ 3: ชุดสกิลเดียว ทุกเอเจนต์

ถ้าสลับใช้หลายเอเจนต์ ลงทะเบียนรีโปสกิลกับ flint ครั้งเดียว — ตัวจัดการสกิลแบบท้องถิ่นก่อน: มันจะ symlink หรือคัดลอกสกิลไปยังทุกไดเรกทอรีเอเจนต์และโปรเจกต์ที่คุณใช้ ทุกอย่างทำงานในเครื่อง — ไม่มีคลาวด์ บัญชี หรือเทเลเมทรี

- [Flint](https://github.com/lcy362/flint)

## จุดที่เอเจนต์ช่วยได้มากที่สุด: โหมดแมนนวล

โหมดแมนนวลหยุดไปป์ไลน์ที่จุดตรวจ: เอเจนต์อ่านแมนนิเฟสต์อาร์ติแฟกต์ แก้ไฟล์ตรงนั้น แสดงว่าขั้นตอนปลายน้ำใดจะรันใหม่ แล้วจึงอนุมัติ "ขัดเกลาเสียงบรรยาย" จึงกลายเป็นคำสั่งเดียว

- [คู่มือโหมดแมนนวล](https://video.lichuanyang.top/th/guides/manual-mode)

## ความต่างของสามสิ่ง

- AGENTS.md — สำหรับแก้โค้ดของโปรเจกต์นี้
- ชุดสกิล — สำหรับใช้งานโปรเจกต์นี้
- หน้านี้ — บทสรุปอ้างอิงที่เว็บไซต์อ้างถึง

## เริ่มเลย

ไม่จำเป็นต้องมีเอเจนต์: Studio บนเว็บไม่ต้องติดตั้ง และเวอร์ชันโฮสต์เองมีความสามารถครบที่สุด

- [คู่มือโฮสต์เอง](https://video.lichuanyang.top/th/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/th/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/th/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top