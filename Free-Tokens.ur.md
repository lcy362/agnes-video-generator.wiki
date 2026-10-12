> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fa)

# مفت ٹوکن: ٹیکسٹ ماڈل API مفت حاصل کرنے کے دو طریقے

AMD Radeon Cloud اور OpenRouter کے مفت ماڈلز کو Agnes Video Generator کے ٹیکسٹ فراہم کنندہ سے جوڑیں اور AI اسکرین رائٹنگ و پرامپٹس بغیر خرچ چلائیں

v7.0.0 سے Agnes Video Generator کی ٹیکسٹ جنریشن تہہ بیرونی فراہم کنندگان قبول کرتی ہے۔ AI اسکرین رائٹنگ، سین پرامپٹس، نظم کی تقسیم، مخطوطہ سیگمنٹیشن اور امیج پرامپٹ کی دوبارہ تحریر اب لازمی نہیں کہ بلٹ اِن Agnes ماڈل پر چلیں — یہ آپ کے خود ترتیب دیے مفت ماڈل پر چل سکتی ہیں۔ ابھی دو آپشن کام کے ہیں: AMD کا سرکاری Radeon Cloud مفت ماڈل API، اور OpenRouter کے وہ مفت ماڈلز جن کا ID `:free` پر ختم ہوتا ہے۔

> 📖 **Official page:** [مفت ٹوکن: ٹیکسٹ ماڈل API مفت حاصل کرنے کے دو طریقے](https://video.lichuanyang.top/ur/guides/free-tokens)
> 🔗 **原文链接：** https://video.lichuanyang.top/ur/guides/free-tokens

## دو مفت آپشن

### AMD Radeon Cloud — AMD کا سرکاری مفت ماڈل API

ٹیکسٹ ماڈلز کے لیے ہم ابھی AMD Radeon Cloud تجویز کرتے ہیں — AMD کا سرکاری مفت ماڈل API۔ دیگر وینڈرز کے مفت ماڈلز بھی معاون ہیں (پیسے والے بھی چلتے ہیں مگر ضرورت نہیں)۔

- key کیسے لیں: Token Factory میں لاگ اِن کریں اور Public Free Model APIs کھولیں (فون، ای میل یا GitHub لاگ اِن کافی ہے — کارڈ کی ضرورت نہیں)۔
- پروٹوکول میں «OpenAI ہم آہنگ» منتخب کریں اور نیچے دیا Base URL استعمال کریں۔
- مفت مشترکہ اینڈ پوائنٹ پر کئی مقبول ماڈلز (جیسے DeepSeek-V4-Flash، Qwen3.8-Flash-Next، MiniCPM5-1B) دستیاب ہیں؛ ایک key سب کے لیے چلتی ہے — اصل فہرست صفحے پر دیکھیں۔
- نوٹ: مشترکہ اینڈ پوائنٹ key اور IP کے حساب سے محدود ہے اور روزانہ حد رکھتا ہے؛ یہ ڈیبگنگ اور ہلکے ٹیکسٹ کاموں کے لیے موزوں ہے، پروڈکشن درجے کے ہائی کنکرنسی API کے لیے نہیں۔

**Base URL (OpenAI ہم آہنگ پروٹوکول)**: `https://developer.amd.com.cn/radeon/api/v1`

- [Token Factory سے key لیں](https://developer.amd.com.cn/radeon/modelapis)

### OpenRouter — مفت ماڈلز کا اجتماع گیٹ وے

OpenRouter کئی وینڈرز کے ماڈلز کو ایک OpenAI ہم آہنگ اینڈ پوائنٹ کے پیچھے جمع کرتا ہے، اور ان میں سے بہت سے مفت ورژن رکھتے ہیں: اگر ماڈل ID `:free` پر ختم ہو تو مفت کال کر سکتے ہیں، اور ایک key تمام ماڈلز کے لیے چلتی ہے۔ جب ایک ساتھ کئی ماڈل چاہیں یا تحریری اسلوب کا موازنہ کرنا ہو تو یہ سہولت دیتا ہے۔

- key کیسے لیں: OpenRouter پر رجسٹر کریں (Google یا GitHub لاگ اِن کافی ہے)، پھر Keys صفحے پر API key بنائیں — کارڈ کی ضرورت نہیں۔
- مفت ماڈلز کی مثالیں: `z-ai/glm-5.2:free`، `qwen/qwen3.8-27b:free`، `google/gemma-4-31b-it:free`، `nvidia/nemotron-3-super-120b-a12b:free` وغیرہ؛ فہرست بدلتی رہتی ہے، سرکاری مفت ماڈل فہرست دیکھیں۔
- حدیں: مفت ورژنز پر فی منٹ اور فی دن درخواستوں کی حد ہے، جو اکاؤنٹ کے اب تک خریدے گئے کریڈٹس کے مطابق طے ہوتی ہے، اور اضافی اکاؤنٹس یا keys اسے بائی پاس نہیں کر سکتیں؛ اپ اسٹریم فراہم کنندہ 429 بھی لوٹا سکتا ہے، ایسی صورت میں دوبارہ کوشش کافی ہے۔
- استعمال: پروٹوکول بھی «OpenAI ہم آہنگ» ہے، Base URL نیچے ہے، اور فراہم کنندہ کی ماڈل فہرست میں ماڈل id (`:free` لاحقے کے ساتھ) ڈال دیں۔

**Base URL (OpenAI ہم آہنگ پروٹوکول)**: `https://openrouter.ai/api/v1`

- [OpenRouter پر key بنائیں](https://openrouter.ai/keys)

## سیلف ہوسٹڈ ورژن میں جوڑنے کے مراحل

1. 1. AMD یا OpenRouter سے مفت key لیں۔
2. 2. سیلف ہوسٹڈ ورژن 7.0.0 یا نیا چلائیں (ویب Studio اب بھی بلٹ اِن Agnes ٹیکسٹ ماڈل استعمال کرتا ہے اور بیرونی فراہم کنندگان نہیں کھولے)۔
3. 3. مقامی Web UI (ڈیفالٹ http://localhost:8765) کھولیں، سیٹنگز میں «فراہم کنندہ انتظام» پر جائیں اور «فراہم کنندہ شامل کریں» دبائیں۔
4. 4. «OpenAI ہم آہنگ» پروٹوکول منتخب کریں، متعلقہ Base URL اور اپنی key پیسٹ کریں، پھر «حاصل کریں» سے ماڈل لیں یا ماڈل id ہاتھ سے لکھیں؛ محفوظ کر کے ٹیکسٹ ماڈل اُس فراہم کنندہ کے ماڈل پر بدل دیں۔

## یاد رکھنے کی باتیں

- یہ سہولت فی الحال صرف سیلف ہوسٹڈ ورژن (v7.0.0 اور اس سے نیا) میں ہے: ویب Studio اب بھی بلٹ اِن Agnes ٹیکسٹ ماڈل استعمال کرتا ہے اور آگے کے ریلیز میں شامل ہوگا۔
- مفت کوٹہ محدود ہے اور کسی بھی وقت بدل سکتا ہے: پہلے چھوٹا کام آزما کر دیکھیں، پھر فیصلہ کریں کہ روزانہ اِسی پر انحصار کرنا ہے یا نہیں۔
- key صرف آپ کے سیلف ہوسٹڈ انسٹینس (یا براؤزر) میں رہتی ہے اور اس سائٹ پر اپ لوڈ نہیں ہوتی — تاہم key عوامی طور پر شیئر نہ کریں۔
- امیج اور ویڈیو ماڈلز کے لیے ابھی موزوں مفت متبادل نہیں ملا، اس لیے وہ ترتیب نہیں دیے جا سکتے؛ اچھا ماڈل جانتے ہوں تو GitHub Issue یا Discussion کھولیں۔

## تخلیق شروع کریں

مفت ٹیکسٹ ماڈل ترتیب دینے کے بعد AI اسکرین رائٹنگ، سین پرامپٹس اور امیج پرامپٹس آپ کے ہی فراہم کنندہ سے جاتے ہیں، اور ویڈیو جنریشن مفت ہی رہتی ہے۔

- [ویب Studio کھولیں](https://video.lichuanyang.top/ur/studio)
- [سیلف ہوسٹنگ گائیڈ](https://video.lichuanyang.top/ur/guides/self-hosting)

## Official Resources

- Official page: https://video.lichuanyang.top/ur/guides/free-tokens
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top