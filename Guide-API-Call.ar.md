> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fa)

> ⚠️ **تم نقل هذه الصفحة. يقدم الموقع الرسمي هذا المحتوى الآن في:** [دليل واجهة Agnes Model API](https://video.lichuanyang.top/ar/api-docs)。对应 wiki 页面：[[API-Docs.ar]]。
> 🔗 **New official page:** https://video.lichuanyang.top/ar/api-docs

# دليل واجهة Agnes Model API

استدعِ نموذج فيديو Agnes مباشرة عبر HTTP — بدون أدوات خارجية، مع أمثلة Python كاملة

## المتطلبات الأساسية

قبل استدعاء الواجهة، تحتاج إلى:

- مفتاح Agnes API صالح (احصل عليه من منصة Agnes السحابية)
- معرفة أساسية بطلبات HTTP (أمثلة Python مقدمة، وأي لغة تعمل)

## نقطة نهاية API

المصادقة — تتطلب جميع طلبات API مصادقة Bearer Token في الترويسة:

## نص الطلب

أرسل طلب POST مع معاملات JSON التالية:

| المعامل | النوع | إلزامي | الوصف |
| --- | --- | --- | --- |
| string | string | نعم | نص وصف الفيديو (بالإنجليزية أو الصينية)، يوصى بـ 20-200 حرف |
| number | string | لا | مدة الفيديو بالثواني، الافتراضي 5، النطاق 3-30 |
| string | string | لا | الدقة: 720p / 1080p، الافتراضي 1080p |
| string | string | لا | أسلوب الفيديو: سينمائي / أنمي / واقعي / تجريدي |
| boolean | string | لا | توليد تعليق صوتي AI، الافتراضي false |
| string | string | لا | لغة التعليق: zh / en / ja / ko إلخ، يتطلب narration=true |
| boolean | string | لا | توليد ترجمات، الافتراضي false |

## مثال Python كامل

مثال Python كامل — أرسل المهمة، واستعلم عن الحالة، واحصل على الفيديو:

لا تريد كتابة كود؟ — جميع استدعاءات API المذكورة أعلاه — المصادقة وتجميع المعاملات واستعلام الحالة وإعادة المحاولة عند الأخطاء — يتولاها عنك Agnes Video Generator بالفعل. فقط افتح متصفحك واكتب فكرتك وولّد الفيديوهات بنقرة واحدة. إنها أبسط طريقة لاستخدام نموذج فيديو Agnes.

## Official Resources

- Official page: https://video.lichuanyang.top/ar/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top