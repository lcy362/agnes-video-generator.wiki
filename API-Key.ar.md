> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# احصل على مفتاح Agnes AI API مجاني — الدليل الكامل

كل قدرة AI في Agnes Video Generator مدعومة بواجهة Agnes المجانية. سجّل في 3 دقائق، واضبطه بثلاث طرق، وابدأ إنشاء فيديوهات AI بتكلفة صفرية.

> 📖 **Official page:** [احصل على مفتاح Agnes AI API مجاني — الدليل الكامل](https://video.lichuanyang.top/ar/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/ar/guides/api-key

## كيف تحصل على المفتاح

1. **افتح صفحة التسجيل**

انتقل إلى platform.agnes-ai.com وسجّل ببريدك الإلكتروني — مجاني تمامًا، بدون بطاقة ائتمانية.
2. **افتح إدارة المفاتيح**

بعد تسجيل الدخول، ابحث عن "API Key" أو "إدارة المفاتيح" في لوحة التحكم.
3. **أنشئ مفتاحك وانسخه**

انقر على إنشاء، ثم انسخ مفتاح API الخاص بك — سلسلة طويلة من الحروف والأرقام. خزّنه في مكان آمن.
4. **ابدأ استخدامه مجانًا**

الصق المفتاح في Web UI أو عيّنه كمتغير بيئة، وابدأ توليد الفيديوهات مجانًا وبدون حدود. (بحد أقصى 16 طلباً في الدقيقة)

## ثلاث طرق للتكوين

اختر أي طريقة — يجب أن يبدأ المبتدئون بالطريقة 1.

### الطريقة 1: الصق في Web UI (موصى بها للمبتدئين)

بعد بدء الخدمة، افتح http://localhost:8765، الصق المفتاح في حقل الإدخال أعلى الصفحة واحفظه — يسري مفعوله فورًا.


### الطريقة 2: متغير البيئة AGNES_API_KEY

الأفضل لنشر Docker والخوادم — لا يظهر المفتاح أبدًا في الواجهة.

```bash
export AGNES_API_KEY="your-api-key"
# Or prefix the start command:
AGNES_API_KEY=your-api-key ./start.sh
```

### الطريقة 3: الضبط عبر API

مكافئ لملء Web UI — جيد للتكوين النصي الآلي.

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## كيف تتحقق من عمل المفتاح

- احفظه وابدأ التوليد — إذا كان المفتاح خاطئًا، يعيد التوليد خطأ 401.
- لا تنسخ مسافات إضافية حول المفتاح؛ مسافة زائدة تكسر المصادقة.

## أين يمكنك استخدام المفتاح

- الـ Demo الرسمي عبر الإنترنت (بدون تثبيت — الصق المفتاح وابدأ)
- Agnes Video Generator المنشور محليًا (راجع دليل الاستضافة الذاتية)
- Studio المستند إلى الويب (جمّع المشاهد في متصفحك)
- استدعاءات Agnes API المباشرة (راجع وثائق API ودليل الاستدعاء)

## أنجز في 3 دقائق — ابدأ الإنشاء الآن

أسرع طريقة للتجربة بمجرد حصولك على المفتاح هي الـ Demo الرسمي عبر الإنترنت — دون تثبيت برامج.

[افتح الـ Demo عبر الإنترنت ←](https://video.lichuanyang.top/ar/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/ar/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top