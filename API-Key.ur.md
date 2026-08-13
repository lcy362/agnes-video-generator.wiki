> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# مفت Agnes AI API کلید حاصل کریں — مکمل گائیڈ

Agnes Video Generator کی ہر AI صلاحیت مفت Agnes API پر مبنی ہے۔ 3 منٹ میں رجسٹر کریں، تین طریقوں سے ترتیب دیں اور زیرو کاسٹ پر AI ویڈیوز بنانا شروع کریں۔

> 📖 **Official page:** [مفت Agnes AI API کلید حاصل کریں — مکمل گائیڈ](https://video.lichuanyang.top/ur/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/ur/guides/api-key

## کلید کیسے حاصل کریں

1. **سائن اپ صفحہ کھولیں**

platform.agnes-ai.com پر جائیں اور اپنے ای میل سے رجسٹر کریں — مکمل طور پر مفت، کریڈٹ کارڈ کی ضرورت نہیں۔
2. **کلید کا انتظام کھولیں**

لاگ ان کے بعد کنسول میں "API Key" یا "Key Management" تلاش کریں۔
3. **اپنی کلید بنائیں اور کاپی کریں**

بنائیں پر کلک کریں، پھر اپنی API کلید کاپی کریں — حروف اور اعداد کی ایک لمبی سٹرنگ۔ اسے کسی محفوظ جگہ رکھیں۔
4. **مفت میں استعمال شروع کریں**

کلید کو Web UI میں چسپاں کریں یا انوائرنمنٹ ویری ایبل کے طور پر سیٹ کریں، اور بغیر کسی حد کے مفت ویڈیوز بنانا شروع کریں۔ (فی منٹ زیادہ سے زیادہ ۱۶ API درخواستیں)

## ترتیب کے تین طریقے

کوئی بھی ایک منتخب کریں — ابتدائی افراد کو طریقہ 1 سے شروع کرنا چاہیے۔

### طریقہ 1: Web UI میں چسپاں کریں (ابتدائی افراد کے لیے تجویز کردہ)

سروس شروع ہونے کے بعد http://localhost:8765 کھولیں، کلید کو صفحے کے اوپر والے ان پٹ باکس میں چسپاں کریں اور محفوظ کریں — فوراً اثر لیتی ہے۔


### طریقہ 2: انوائرنمنٹ ویری ایبل AGNES_API_KEY

Docker اور سرور ڈپلائمنٹ کے لیے بہترین — کلید کبھی UI میں نہیں آتی۔

```bash
export AGNES_API_KEY="your-api-key"
# Or prefix the start command:
AGNES_API_KEY=your-api-key ./start.sh
```

### طریقہ 3: API کے ذریعے سیٹ کریں

Web UI میں بھرنے کے مترادف — اسکرپٹڈ کنفیگریشن کے لیے موزوں۔

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## کلید کام کرتی ہے اس کی تصدیق کیسے کریں

- محفوظ کریں اور جنریشن شروع کریں — اگر کلید غلط ہو تو جنریشن 401 خرابی لوٹاتی ہے۔
- کلید کے ارد گرد اضافی اسپیس کاپی نہ کریں؛ ایک اضافی اسپیس تصدیق توڑ دیتی ہے۔

## کلید کہاں استعمال کر سکتے ہیں

- آفیشل ویب سائٹ آن لائن Demo (انسٹالیشن نہیں — کلید چسپاں کریں اور شروع)
- مقامی طور پر ڈپلائے کردہ Agnes Video Generator (سیلف ہوسٹنگ گائیڈ دیکھیں)
- ویب پر مبنی Studio (اپنے براؤزر میں مناظر جوڑیں)
- براہ راست Agnes API کالز (API دستاویزات اور کال گائیڈ دیکھیں)

## 3 منٹ میں مکمل — ابھی تخلیق شروع کریں

کلید ملنے کے بعد اسے آزمائش کرنے کا تیز ترین طریقہ آفیشل آن لائن Demo ہے — انسٹال کرنے کے لیے کوئی سافٹ ویئر نہیں۔

[آن لائن Demo کھولیں ←](https://video.lichuanyang.top/ur/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/ur/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top