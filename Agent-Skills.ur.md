> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# اس پروجیکٹ کو اے آئی ایجنٹ سے چلائیں

ایک اسکل انسٹال کریں، پھر صرف مطلوبہ نتیجہ بتائیں

یہ اسکل خودمختار ہے — خود سروس انسٹال کرتی ہے، ویڈیو بناتی ہے اور ناکامی کی وجہ تلاش کرتی ہے؛ یہ پروجیکٹ صرف وہ انجن ہے جسے یہ چلاتی ہے۔ آپ کو یہ ریپو clone کرنے یا کوئی کمانڈ یاد رکھنے کی ضرورت نہیں۔

> 📖 **Official page:** [اس پروجیکٹ کو اے آئی ایجنٹ سے چلائیں](https://video.lichuanyang.top/ur/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/ur/guides/agent-skills

## یہ کیا کرتی ہے: ایک چکر

- انسٹال: ماحول جانچیں، رضامندی لیں، سروس کو `~/.agnes-video` میں رکھیں، چلائیں اور تصدیق کریں
- بنائیں: پائپ لائن منتخب کریں، API کی محفوظ طریقے سے لیں، ٹاسک بھیجیں اور پیش رفت بتائیں
- فراہم کریں: فائل آؤٹ پٹ ڈائریکٹری میں کاپی کریں اور راستہ، دورانیہ و ریزولوشن بتائیں
- تشخیص: ناکامی پر ثبوت جمع کریں اور طے کریں کہ کنفگ، اپ اسٹریم صلاحیت یا اصل نقص ہے
- مرمت: آپ کی رضامندی کے بعد چھوٹا نقص ٹھیک کریں، پری فلائٹ چلائیں اور PR کھولیں

## انسٹال: دو کمانڈز

**تجویز کردہ: flint سے انسٹال کریں**

flint ایک لوکل فرسٹ، اوپن سورس اسکل مینیجر ہے: اس اسکل کو ایک بار رجسٹر کریں اور کسی بھی ایجنٹ یا پروجیکٹ ڈائریکٹری میں تقسیم کریں۔ یہ صرف لوکل ذرائع پڑھتا ہے اور آپ کی طرف سے clone نہیں کرتا، اس لیے رجسٹر کرنے کا ذریعہ وہی ڈائریکٹری ہے جو اوپر clone کی گئی۔ مفت اور اوپن سورس؛ اسٹار خوش آمدید۔

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**ایجنٹ خود سروس انسٹال کرتا ہے**

اسکل ضرورت کے مطابق سروس انسٹال اور چلاتی ہے، اس لیے پہلے کچھ clone کرنے کی ضرورت نہیں۔ رن ٹائم، کنفگ اور تیار ویڈیوز ایک ہی ڈیٹا روٹ میں رہتے ہیں، اور اگلی بار کچھ بھی انسٹال نہیں ہوتا۔

**یا: ہاتھ سے کاپی کریں (flint کے بغیر)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

وہی اسکل ایک عام ڈائریکٹری ہے: اسے پروجیکٹ کے .agents/skills/ میں کاپی کریں (جو بھی ایجنٹ اس ڈائریکٹری کو پڑھتا ہے استعمال کر سکتا ہے)۔ قیمت: ہر پروجیکٹ اور ہر نئے ایجنٹ کے لیے دہرانا۔

## انسٹال کے بعد نتیجہ طلب کریں

- میرا ٹاسک ناکام ہو گیا — وجہ تلاش کرو اور بتاؤ کہ ٹھیک کرنا مناسب ہے یا نہیں۔
- کریئیٹو ویڈیو بغیر آواز کے آیا۔ مجھے بیان اور سب ٹائٹل چاہیے — سیٹ کرو اور چلاؤ۔
- میرا مکمل شدہ ٹاسک لیں، اسٹوری بورڈ پرامپٹ بہتر کریں، پھر صرف متاثرہ حصہ دوبارہ بنائیں۔

- [اسکل ریپوزٹری](https://github.com/lcy362/agnes-video-generator-skills)
- [مکمل گائیڈ (ریپوزٹری دستاویزات)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## جہاں ایجنٹ سب سے زیادہ مددگار ہے: مینوئل موڈ

مینوئل موڈ پائپ لائن کو ایک چیک پوائنٹ پر روکتا ہے: ایجنٹ آرٹی فیکٹ مینی فیسٹ پڑھتا ہے، فائل کو وہیں ایڈٹ کرتا ہے، دکھاتا ہے کہ کون سے اگلے مراحل دوبارہ چلیں گے، پھر منظوری دیتا ہے۔ "بیان نکھارو" ایک ہی درخواست بن جاتا ہے۔

- [مینوئل موڈ گائیڈ](https://video.lichuanyang.top/ur/guides/manual-mode)

## ابھی شروع کریں

ایجنٹ لازمی نہیں: ویب اسٹوڈیو میں انسٹال درکار نہیں، اور سیلف ہوسٹڈ ورژن سب سے زیادہ قابل ہے۔

- [سیلف ہوسٹنگ گائیڈ](https://video.lichuanyang.top/ur/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/ur/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/ur/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top