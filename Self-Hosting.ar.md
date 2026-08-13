> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fa)

# دليل الاستضافة الذاتية — شغّل مولّد فيديو AI مجانًا بـ 4 طرق

شغّل Agnes Video Generator على جهازك أو خادمك: يدوي، Docker، npm أو AI Agent — اختر أي طريقة، مجاني تمامًا، بدون GPU.

> 📖 **Official page:** [دليل الاستضافة الذاتية — شغّل مولّد فيديو AI مجانًا بـ 4 طرق](https://video.lichuanyang.top/ar/guides/self-hosting)
> 🔗 **原文链接：** https://video.lichuanyang.top/ar/guides/self-hosting

## متطلبات البيئة

تأكد من أن جهازك يلبي هذه المتطلبات قبل النشر (تخطَّ هذا إذا اخترت Docker — الصورة تشمل كل شيء):

- Python 3.10+ (مطلوب للطريقتين اليدوية وnpm)
- ffmpeg (للطريقة اليدوية فقط؛ Docker وnpm يتضمنانه)
- Node.js 18+ (طريقة npm فقط)
- Git (لاستنساخ المستودع)
- بدون GPU، بدون ذاكرة كبيرة — جميع عمليات حساب AI تتم في السحابة، أي كمبيوتر محمول عادي يكفي

## أربع طرق للنشر

اختر أي طريقة وتبدأ الخدمة؛ افتح http://localhost:8765 في متصفحك.

### الطريقة أ: النشر اليدوي (start.sh)

الطريقة الأكثر تقليدية — رائعة إذا أردت رؤية كل خطوة مما يحدث.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
./start.sh
```

ينشئ السكربت تلقائيًا بيئة افتراضية، ويثبّت الاعتماديات ويفتح المتصفح. البدء اليدوي: python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python server.py

### الطريقة ب: النشر عبر Docker

بدون الحاجة إلى تثبيت Python أو ffmpeg — أمر واحد للبدء؛ تنشر الصور إلى GHCR وDocker Hub لـ linux/amd64 وlinux/arm64.

```bash
docker run -d -p 8765:8765 \
  -e AGNES_API_KEY=<your-api-key> \
  -v ~/agnes-data/working:/app/.working_dir \
  -v ~/agnes-data/config:/app/.agnes_config \
  ghcr.io/lcy362/free-short-video:latest
```

لمستخدمي Docker Hub: استبدل اسم الصورة بـ lcy362/free-short-video:latest. ثبّت دائمًا مجلدي البيانات، وإلا فستفقد فيديوهاتك وإعداداتك عند إعادة إنشاء الحاوية. في PowerShell، استبدل علامات \ باستمرار السطر بعلامات backticks `.

### الطريقة ج: النشر عبر npm (CLI)

أمر واحد يبدأ الخدمة كاملة — بدون استنساخ، بدون إعداد بيئة يدوي، وffmpeg مضمّن تلقائيًا.

```bash
npx free-short-video
# Or install globally and run: free-short-video (short alias: fsv)
AGNES_API_KEY=<your-api-key> npx free-short-video
```

الخيارات: --port <n> لتغيير المنفذ، و--host 0.0.0.0 لوصول الشبكة المحلية، و--no-open لتخطي فتح المتصفح تلقائيًا. ينشئ التشغيل الأول بيئة افتراضية ويثبّت الاعتماديات تلقائيًا.

### الطريقة د: النشر بمساعدة AI Agent

المشروع مصمم لمساعدي البرمجة AI — دع وكيلًا يتولى النشر نيابة عنك.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
# Then tell your AI agent:
"Read this project's AGENTS.md, install dependencies, configure the API key, and start the service."
```

يأتي المشروع مع دليل نشر AGENTS.md يتضمن قائمة تحقق من أربع طبقات يجريها الوكيل ويقدم تقريرًا عنها.

## كيف تتحقق من النشر

- يفتح المتصفح (أو تزور) http://localhost:8765 — رؤية واجهة Agnes Video Generator تعني النجاح
- الصق مفتاح API المجاني في أعلى الصفحة وابدأ التوليد
- مرجع زمني: فيديو بسيط ≈ 1-3 دقائق، فيديو إبداعي طويل (5 مشاهد) ≈ 10-20 دقيقة

## نصائح الاستخدام

- الاستئناف: بعد الانقطاع، أعد تشغيل الخدمة وانقر 'استئناف' على المهمة غير المكتملة في قائمة المهام
- مجلد المخرجات: تعيش جميع الملفات في .working_dir/{timestamp}_{task_id}/؛ وfinal_video.mp4 هو الفيديو النهائي (مع التعليق الصوتي والترجمات)
- المنفذ مشغول: إذا كان المنفذ 8765 مستخدمًا، شغّل lsof -ti:8765 | xargs kill على macOS/Linux؛ على Windows استخدم netstat -ano | findstr :8765 للعثور على PID ثم taskkill
- يوجد حد معدل 16 استدعاء API في الدقيقة — يبقي الخدمة مجانية؛ ليس جهازك بطيئًا

## لا تريد التثبيت؟

افتح الموقع الرسمي وجرّبه عبر الإنترنت مجانًا — دون الحاجة إلى تثبيت.

[جرّبه عبر الإنترنت ←](https://video.lichuanyang.top)

## Official Resources

- Official page: https://video.lichuanyang.top/ar/guides/self-hosting
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top