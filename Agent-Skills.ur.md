> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# اس پروجیکٹ کو اے آئی ایجنٹ سے چلائیں

"ایجنٹ پروجیکٹ پڑھے" سے "ہر ایجنٹ میں ایک ہی اسکل سیٹ" تک — تین سطحیں

اس پروجیکٹ میں اے آئی کوڈنگ اسسٹنٹس کے لیے لکھا گیا AGENTS.md شامل ہے: یہ ایک دستاویز پڑھ کر ایجنٹ پروجیکٹ انسٹال کر سکتا ہے، ویڈیو بنا سکتا ہے اور ناکامی کی وجہ جان سکتا ہے۔ "پہلے سیکھنے" کا مرحلہ چھوڑنا ہے تو اسکل سیٹ انسٹال کریں۔ کئی ایجنٹس استعمال کرتے ہیں؟ تیسری سطح موجود ہے۔

> 📖 **Official page:** [اس پروجیکٹ کو اے آئی ایجنٹ سے چلائیں](https://video.lichuanyang.top/ur/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/ur/guides/agent-skills

## تین سطحیں

### 1. سطح 1: ایجنٹ کو اس ریپوزٹری کی طرف متوجہ کریں

ریپوزٹری میں AGENTS.md ہے جس میں ماحول کی ضروریات، چار سطحی ڈپلائے چیک لسٹ اور مشترکہ قواعد (لاگ سابقے، ری ٹرائی ماڈل، i18n قواعد) شامل ہیں۔ کلون کریں اور نیچے دیا جملہ اپنے ایجنٹ کو دیں۔

> اس پروجیکٹ کا AGENTS.md پڑھو، ڈیپنڈنسیاں انسٹال کرو، API کلید سیٹ کرو اور سرور چالو کرو۔

> ڈپلائے کی تصدیقی جانچ چلاؤ۔

حد: AGENTS.md ریپوزٹری میں رہتا ہے، اس لیے ایجنٹ کو اس تک رسائی چاہیے — اور یہ کوڈ بدلنے اور پروجیکٹ چلانے دونوں کو شامل کرتا ہے۔

### 2. سطح 2: اسکل سیٹ انسٹال کریں

اسکل سیٹ روزمرہ کاموں کو تین تیار اسکلز میں سمیٹتا ہے تاکہ ایجنٹ کو پروجیکٹ پہلے سے سمجھنے کی ضرورت نہ رہے۔ اس میں صرف دستاویزات اور چھوٹی اسکرپٹس ہیں — سروس کوڈ نہیں، اور کوئی کلید ان سے نہیں گزرتی۔

**تین اسکلز**

- استعمال: ڈپلائے، موڈ کا انتخاب، ٹاسک جمع کرنا اور نگرانی، مینوئل موڈ چیک پوائنٹس پر آرٹی فیکٹ میں ترمیم
- مسئلہ حل: ناکامی کی اصل وجہ اور یہ کہ اسے ٹھیک کرنا مناسب ہے یا نہیں
- شراکت: کوڈ بدلنا اور PR کو CI سے گزارنا

**انسٹال کیسے کریں**

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git /tmp/agnes-skills
cp -R /tmp/agnes-skills/skills/* .agents/skills/
```

اسکلز اپنی ریپوزٹری کے skills/ فولڈر میں ہیں — یہی ترتیب flint سمجھتا ہے۔ آپ انہیں پروجیکٹ میں ہاتھ سے بھی کاپی کر سکتے ہیں۔

**انسٹال کے بعد نتیجہ طلب کریں**

- میرا ٹاسک ناکام ہو گیا — وجہ تلاش کرو اور بتاؤ کہ ٹھیک کرنا مناسب ہے یا نہیں۔
- کریئیٹو ویڈیو بغیر آواز کے آیا۔ مجھے بیان اور سب ٹائٹل چاہیے — سیٹ کرو اور چلاؤ۔
- میرا مکمل شدہ ٹاسک لیں، اسٹوری بورڈ پرامپٹ بہتر کریں، پھر صرف متاثرہ حصہ دوبارہ بنائیں۔

- [اسکل ریپوزٹری](https://github.com/lcy362/agnes-video-generator-skills)
- [مکمل گائیڈ (ریپوزٹری دستاویزات)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### 3. سطح 3: ایک اسکل سیٹ، تمام ایجنٹس

اگر آپ کئی ایجنٹس استعمال کرتے ہیں تو اسکل ریپوزٹری کو flint میں ایک بار رجسٹر کریں — یہ مقامی ترجیحی اسکل منیجر ہے: symlink یا کاپی کے ذریعے آپ کے ہر ایجنٹ اور پروجیکٹ فولڈر تک اسکلز پہنچاتا ہے۔ سب کچھ مقامی طور پر چلتا ہے — کلاؤڈ، اکاؤنٹ یا ٹیلی میٹری نہیں۔

```bash
npx flint-skills-hub
```

- [Flint](https://github.com/lcy362/flint)

## جہاں ایجنٹ سب سے زیادہ مددگار ہے: مینوئل موڈ

مینوئل موڈ پائپ لائن کو ایک چیک پوائنٹ پر روکتا ہے: ایجنٹ آرٹی فیکٹ مینی فیسٹ پڑھتا ہے، فائل کو وہیں ایڈٹ کرتا ہے، دکھاتا ہے کہ کون سے اگلے مراحل دوبارہ چلیں گے، پھر منظوری دیتا ہے۔ "بیان نکھارو" ایک ہی درخواست بن جاتا ہے۔

- [مینوئل موڈ گائیڈ](https://video.lichuanyang.top/ur/guides/manual-mode)

## تینوں میں فرق

- AGENTS.md — اس پروجیکٹ کا کوڈ بدلنے کے لیے
- اسکل سیٹ — اس پروجیکٹ کو چلانے کے لیے
- یہ صفحہ — وہ مستند خلاصہ جس کا سائٹ حوالہ دیتی ہے

## ابھی شروع کریں

ایجنٹ لازمی نہیں: ویب اسٹوڈیو میں انسٹال درکار نہیں، اور سیلف ہوسٹڈ ورژن سب سے زیادہ قابل ہے۔

- [سیلف ہوسٹنگ گائیڈ](https://video.lichuanyang.top/ur/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/ur/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/ur/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top