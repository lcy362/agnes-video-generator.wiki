> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fa)

# โทเคนฟรี: สองวิธีใช้ API โมเดลข้อความโดยไม่เสียเงิน

เชื่อมโมเดลฟรีของ AMD Radeon Cloud และ OpenRouter เข้ากับผู้ให้บริการข้อความของ Agnes Video Generator แล้วรันการเขียนบท AI และพรอมป์แบบไม่มีค่าใช้จ่าย

ตั้งแต่ v7.0.0 ชั้นการสร้างข้อความของ Agnes Video Generator รองรับผู้ให้บริการภายนอก การเขียนบท AI พรอมป์ฉาก การแยกบทกวี การแบ่งส่วนต้นฉบับ และการเขียนพรอมป์รูปภาพใหม่ ไม่จำเป็นต้องรันบนโมเดล Agnes ที่มีมาให้อีกต่อไป แต่รันบนโมเดลฟรีที่คุณตั้งค่าเองได้ สองตัวเลือกที่ควรใช้ตอนนี้คือ API โมเดลฟรี Radeon Cloud อย่างเป็นทางการของ AMD และโมเดลฟรีของ OpenRouter ที่ ID ลงท้ายด้วย `:free`

> 📖 **Official page:** [โทเคนฟรี: สองวิธีใช้ API โมเดลข้อความโดยไม่เสียเงิน](https://video.lichuanyang.top/th/guides/free-tokens)
> 🔗 **原文链接：** https://video.lichuanyang.top/th/guides/free-tokens

## สองตัวเลือกฟรี

### AMD Radeon Cloud — API โมเดลฟรีอย่างเป็นทางการของ AMD

สำหรับโมเดลข้อความ ตอนนี้เราแนะนำ AMD Radeon Cloud — API โมเดลฟรีอย่างเป็นทางการของ AMD ทั้งยังรองรับโมเดลฟรีของผู้ให้บริการรายอื่นด้วย (โมเดลเสียเงินก็ใช้ได้ แต่ไม่จำเป็น)

- วิธีรับคีย์: ล็อกอิน Token Factory แล้วเปิด Public Free Model APIs (ใช้เบอร์โทร อีเมล หรือล็อกอิน GitHub ก็ได้ ไม่ต้องผูกบัตร)
- เลือกโปรโตคอลที่รองรับ OpenAI แล้วใช้ Base URL ด้านล่าง
- เอนด์พอยต์แบบใช้ร่วมฟรีมีหลายโมเดลยอดนิยม (เช่น DeepSeek-V4-Flash, Qwen3.8-Flash-Next, MiniCPM5-1B) ใช้คีย์เดียวได้ทุกโมเดล — ดูรายการจริงในหน้าเว็บ
- ข้อควรทราบ: เอนด์พอยต์แบบใช้ร่วมจำกัดตามคีย์และ IP และมีเพดานรายวัน เหมาะกับการดีบักและงานข้อความเบา ๆ ไม่เหมาะเป็น API ระดับโปรดักชันที่รองรับโหลดสูง

**Base URL (โปรโตคอลที่รองรับ OpenAI)**: `https://developer.amd.com.cn/radeon/api/v1`

- [รับคีย์ที่ Token Factory](https://developer.amd.com.cn/radeon/modelapis)

### OpenRouter — เกตเวย์รวมโมเดลฟรี

OpenRouter รวมโมเดลจากหลายผู้ให้บริการไว้หลังเอนด์พอยต์เดียวที่รองรับ OpenAI และหลายตัวมีเวอร์ชันฟรี: ถ้า ID โมเดลลงท้ายด้วย `:free` ก็เรียกได้ฟรี และคีย์เดียวใช้ได้กับทุกโมเดล สะดวกเมื่ออยากได้หลายโมเดลพร้อมกันหรืออยากเทียบสไตล์การเขียน

- วิธีรับคีย์: สมัคร OpenRouter (ล็อกอิน Google หรือ GitHub ก็ได้) แล้วสร้าง API key ในหน้า Keys ไม่ต้องผูกบัตร
- ตัวอย่างโมเดลฟรี: `z-ai/glm-5.2:free`, `qwen/qwen3.8-27b:free`, `google/gemma-4-31b-it:free`, `nvidia/nemotron-3-super-120b-a12b:free` และอื่น ๆ รายการเปลี่ยนได้ตลอด โปรดดูรายการโมเดลฟรีอย่างเป็นทางการ
- ข้อจำกัด: เวอร์ชันฟรีมีเพดานคำขอต่อนาทีและต่อวัน แบ่งระดับตามเครดิตสะสมที่บัญชีเคยซื้อ และการเพิ่มบัญชีหรือคีย์ไม่สามารถเลี่ยงได้ ผู้ให้บริการต้นทางก็อาจตอบ 429 ได้ ซึ่งแค่ลองใหม่ก็พอ
- วิธีใช้: โปรโตคอลก็รองรับ OpenAI, Base URL อยู่ด้านล่าง และเพียงใส่ id โมเดล (พร้อมส่วนต่อท้าย `:free`) ลงในรายการโมเดลของผู้ให้บริการ

**Base URL (โปรโตคอลที่รองรับ OpenAI)**: `https://openrouter.ai/api/v1`

- [สร้างคีย์ที่ OpenRouter](https://openrouter.ai/keys)

## ขั้นตอนเชื่อมในเวอร์ชันโฮสต์เอง

1. 1. รับคีย์ฟรีจาก AMD หรือ OpenRouter
2. 2. รันเวอร์ชันโฮสต์เอง 7.0.0 หรือใหม่กว่า (Studio เว็บยังใช้โมเดลข้อความ Agnes ที่มีมาให้ และยังไม่เปิดผู้ให้บริการภายนอก)
3. 3. เปิด Web UI ในเครื่อง (ค่าเริ่มต้น http://localhost:8765) ไปที่ ‘การจัดการผู้ให้บริการ’ ในการตั้งค่า แล้วกด ‘เพิ่มผู้ให้บริการ’
4. 4. เลือกโปรโตคอลที่รองรับ OpenAI วาง Base URL ที่ตรงกันกับคีย์ของคุณ แล้วกด ‘ดึง’ หรือพิมพ์ id โมเดลเอง บันทึกแล้วเปลี่ยนโมเดลข้อความไปเป็นโมเดลของผู้ให้บริการนั้น

## สิ่งที่ควรจำ

- ความสามารถนี้มีเฉพาะในเวอร์ชันโฮสต์เอง (v7.0.0 ขึ้นไป) เท่านั้น: Studio เว็บยังใช้โมเดลข้อความ Agnes ที่มีมาให้ และจะตามมาในรุ่นถัดไป
- โควตาฟรีมีจำกัดและเปลี่ยนได้ตลอด: ลองงานเล็ก ๆ ก่อน แล้วค่อยตัดสินใจว่าจะใช้เป็นหลักทุกวันหรือไม่
- คีย์ถูกเก็บไว้ในอินสแตนซ์ที่คุณโฮสต์เอง (หรือเบราว์เซอร์) เท่านั้น ไม่ถูกอัปโหลดมาที่ไซต์นี้ แต่ก็อย่าแชร์คีย์ต่อสาธารณะ
- โมเดลภาพและวิดีโอยังไม่มีตัวเลือกฟรีที่เหมาะ จึงยังตั้งค่าไม่ได้ หากรู้จักโมเดลที่ดี ยินดีเปิด GitHub Issue หรือ Discussion

## เริ่มสร้างสรรค์

เมื่อตั้งค่าโมเดลข้อความฟรีแล้ว การเขียนบท AI พรอมป์ฉาก และพรอมป์ภาพจะผ่านผู้ให้บริการของคุณเอง ส่วนการสร้างวิดีโอยังฟรีเหมือนเดิม

- [เปิด Studio เว็บ](https://video.lichuanyang.top/th/studio)
- [คู่มือโฮสต์เอง](https://video.lichuanyang.top/th/guides/self-hosting)

## Official Resources

- Official page: https://video.lichuanyang.top/th/guides/free-tokens
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top