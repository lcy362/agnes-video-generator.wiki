> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fa)

# سیلف ہوسٹنگ گائیڈ — AI ویڈیو جنریٹر مفت چلائیں، 4 طریقے

Agnes Video Generator کو اپنے کمپیوٹر یا سرور پر چلائیں: دستی، Docker، npm یا AI Agent — کوئی بھی منتخب کریں، مکمل طور پر مفت، GPU کی ضرورت نہیں۔

> 📖 **Official page:** [سیلف ہوسٹنگ گائیڈ — AI ویڈیو جنریٹر مفت چلائیں، 4 طریقے](https://video.lichuanyang.top/ur/guides/self-hosting)
> 🔗 **原文链接：** https://video.lichuanyang.top/ur/guides/self-hosting

## ماحولیاتی تقاضے

ڈپلائے کرنے سے پہلے یقینی بنائیں کہ آپ کی مشین ان تقاضوں کو پورا کرتی ہے (اگر آپ Docker منتخب کرتے ہیں تو یہ چھوڑ دیں — امیج سب کچھ ساتھ لاتی ہے):

- Python 3.10+ (دستی اور npm طریقوں کے لیے درکار)
- ffmpeg (صرف دستی طریقہ؛ Docker اور npm اسے ساتھ لاتے ہیں)
- Node.js 18+ (صرف npm طریقہ)
- Git (ریپوزٹری کلون کرنے کے لیے)
- نہ GPU، نہ بڑی RAM کی ضرورت — تمام AI کمپیوٹیشن کلاؤڈ پر ہوتی ہے، ایک عام لیپ ٹاپ کافی ہے

## چار ڈپلائمنٹ طریقے

کوئی بھی ایک منتخب کریں اور سروس شروع ہو جاتی ہے؛ اپنے براؤزر میں http://localhost:8765 کھولیں۔

### طریقہ A: دستی ڈپلائمنٹ (start.sh)

سب سے روایتی طریقہ — اگر آپ دیکھنا چاہتے ہیں کہ ہر مرحلے پر کیا ہوتا ہے تو بہترین۔

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
./start.sh
```

یہ اسکرپٹ خود بخود ورچوئل ماحول بناتا ہے، ڈیپنڈنسیز انسٹال کرتا ہے اور براؤزر کھولتا ہے۔ دستی آغاز: python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python server.py

### طریقہ B: Docker ڈپلائمنٹ

نہ Python اور نہ ffmpeg انسٹالیشن — ایک کمانڈ سے شروع؛ امیجز linux/amd64 اور linux/arm64 کے لیے GHCR اور Docker Hub دونوں پر شائع ہوتی ہیں۔

```bash
docker run -d -p 8765:8765 \
  -e AGNES_API_KEY=<your-api-key> \
  -v ~/agnes-data/working:/app/.working_dir \
  -v ~/agnes-data/config:/app/.agnes_config \
  ghcr.io/lcy362/free-short-video:latest
```

Docker Hub صارفین: امیج کا نام lcy362/free-short-video:latest سے بدلیں۔ دونوں ڈیٹا ڈائریکٹریز کو ہمیشہ ماؤنٹ کریں، ورنہ کنٹینر دوبارہ بننے پر آپ کی ویڈیوز اور سیٹنگز ضائع ہو جائیں گی۔ PowerShell میں \ کی بجائے بیک ٹک ` استعمال کریں۔

### طریقہ C: npm ڈپلائمنٹ (CLI)

ایک کمانڈ پوری سروس شروع کرتی ہے — نہ کلوننگ، نہ دستی ماحول سیٹ اپ، ffmpeg خود بخود شامل ہوتا ہے۔

```bash
npx free-short-video
# Or install globally and run: free-short-video (short alias: fsv)
AGNES_API_KEY=<your-api-key> npx free-short-video
```

آپشنز: پورٹ تبدیل کرنے کے لیے --port <n>، LAN رسائی کے لیے --host 0.0.0.0، براؤزر خود بخود کھلنے سے روکنے کے لیے --no-open۔ پہلی بار چلانے پر ورچوئل ماحول بنتا ہے اور ڈیپنڈنسیز خود بخود انسٹال ہوتی ہیں۔

### طریقہ D: AI Agent معاون ڈپلائمنٹ

پروجیکٹ AI کوڈنگ اسسٹنٹس کے لیے ڈیزائن کیا گیا ہے — ڈپلائمنٹ کسی Agent سے کرائیں۔

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
# Then tell your AI agent:
"Read this project's AGENTS.md, install dependencies, configure the API key, and start the service."
```

پروجیکٹ کے ساتھ AGENTS.md ڈپلائمنٹ گائیڈ آتا ہے جس میں چار پرت کی تصدیقی چیک لسٹ ہے جسے Agent مکمل کر کے رپورٹ کرتا ہے۔

## ڈپلائمنٹ کی تصدیق کیسے کریں

- براؤزر کھلتا ہے (یا آپ کھولتے ہیں) http://localhost:8765 — Agnes Video Generator UI نظر آنا کامیابی ہے
- صفحے کے اوپر اپنی مفت API کلید چسپاں کریں اور جنریشن شروع کریں
- وقت کا حوالہ: سادہ ویڈیو ≈ 1-3 منٹ، تخلیقی لمبی ویڈیو (5 مناظر) ≈ 10-20 منٹ

## استعمال کی تجاویز

- ریزیم: رکاوٹ کے بعد سروس دوبارہ شروع کریں اور ٹاسک فہرست میں نامکمل ٹاسک پر 'جاری رکھیں' پر کلک کریں
- آؤٹ پٹ ڈائریکٹری: تمام آرٹیفیکٹس .working_dir/{timestamp}_{task_id}/ میں رہتے ہیں؛ final_video.mp4 حتمی ویڈیو ہے (وائس اوور اور سب ٹائٹلز کے ساتھ)
- پورٹ مصروف: اگر پورٹ 8765 مصروف ہے تو macOS/Linux پر lsof -ti:8765 | xargs kill چلائیں؛ Windows پر netstat -ano | findstr :8765 سے PID تلاش کریں، پھر taskkill کریں
- API کالز کی شرح کی حد 16 فی منٹ ہے — یہ سروس کو مفت رکھتی ہے؛ یہ آپ کے کمپیوٹر کا سست ہونا نہیں ہے

## انسٹال نہیں کرنا چاہتے؟

آفیشل ویب سائٹ کھولیں اور مفت میں آن لائن آزمائیں — انسٹالیشن کی ضرورت نہیں۔

[آن لائن آزمائیں ←](https://video.lichuanyang.top)

## Official Resources

- Official page: https://video.lichuanyang.top/ur/guides/self-hosting
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top