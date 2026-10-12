> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# دع وكيل ذكاء اصطناعي يدير هذا المشروع

من «يقرأ الوكيل المشروع» إلى «حزمة مهارات واحدة في كل وكيل» — ثلاث مستويات

يتضمّن هذا المشروع ملف AGENTS.md مكتوبًا لمساعدي البرمجة بالذكاء الاصطناعي: بقراءة هذا الملف وحده يستطيع الوكيل تثبيت المشروع وإنشاء الفيديو ومعرفة سبب فشل التشغيل. أتريد تجاوز خطوة «التعلّم أولًا»؟ ثبّت حزمة المهارات. تتنقل بين عدة وكلاء؟ هناك مستوى ثالث.

> 📖 **Official page:** [دع وكيل ذكاء اصطناعي يدير هذا المشروع](https://video.lichuanyang.top/ar/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/ar/guides/agent-skills

## ثلاث مستويات

### 1. المستوى الأول: وجّه الوكيل إلى هذا المستودع

يضم المستودع ملف AGENTS.md فيه متطلبات البيئة وقائمة التحقق من النشر بأربع طبقات والاتفاقيات المشتركة (بادئات السجل، نموذج إعادة المحاولة، قواعد i18n). استنسخه ثم أعطِ وكيلك الجملة أدناه.

> اقرأ ملف AGENTS.md في هذا المشروع، وثبّت الاعتماديات، واضبط مفتاح API، ثم شغّل الخادم.

> نفّذ فحوص التحقق من النشر.

القيد: ملف AGENTS.md داخل المستودع، لذا يجب أن يستطيع الوكيل قراءته، وهو يغطي تعديل الشيفرة وتشغيل المشروع معًا.

### 2. المستوى الثاني: ثبّت حزمة المهارات

تجمع الحزمة المهام اليومية في ثلاث مهارات جاهزة، فلا يحتاج الوكيل إلى دراسة المشروع من الصفر. وهي وثائق وسكربتات صغيرة فقط — لا شيفرة خدمة، ولا يمر أي مفتاح عبرها.

**المهارات الثلاث**

- الاستخدام: النشر، اختيار النمط، إرسال المهمة ومتابعتها، وتعديل المخرجات عند نقاط تحقق النمط اليدوي
- استكشاف الأعطال: إيجاد السبب الحقيقي للفشل وما إذا كان يستحق الإصلاح
- المساهمة: تعديل الشيفرة وإمرار طلب السحب عبر التكامل المستمر

**مستحسن: التثبيت عبر flint**

flint مدير مهارات محلي المصدر ومفتوح: احتفظ بالمهارات في مكان واحد، وسجّلها مرة واحدة، ثم وزّعها على أي مجلد وكيل أو مشروع. يقرأ المصادر المحلية فقط ولا يستنسخ نيابة عنك — المصدر الذي تسجّله هو المجلد المستنسخ أعلاه. مفتوح ومجاني، ونجمة منك محل تقدير.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory
```

**أو: النسخ يدويًا (بدون flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

المهارات نفسها مجلدات عادية — انسخها إلى .agents/skills/ في مشروعك (يعمل مع أي وكيل يقرأ ذلك المجلد). المقابل: تكرار ذلك لكل مشروع ولكل وكيل جديد.

**بعد التثبيت، اطلب النتائج**

- فشلت مهمتي — اكتشف السبب وأخبرني إن كان يستحق الإصلاح.
- جاء الفيديو الإبداعي بلا صوت. أريد تعليقًا صوتيًا وترجمات — اضبطها وشغّلها.
- خُذ مهمتي المكتملة، وحسّن أوامر لوحة القصة، ثم أعد إنشاء المتأثر فقط.

- [مستودع المهارات](https://github.com/lcy362/agnes-video-generator-skills)
- [الدليل الكامل (وثائق المستودع)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### 3. المستوى الثالث: حزمة واحدة لكل الوكلاء

إذا كنت تتنقل بين عدة وكلاء، سجّل مستودع المهارات مرة واحدة في flint، وهو مدير مهارات محلي: يربط المهارات أو ينسخها إلى كل مجلد وكيل ومشروع تستخدمه. كل شيء يعمل محليًا — بلا سحابة أو حساب أو قياس عن بُعد.

- [Flint](https://github.com/lcy362/flint)

## حيث يفيد الوكيل أكثر: النمط اليدوي

يوقف النمط اليدوي خط الإنتاج عند نقطة تحقق: يقرأ الوكيل بيان المخرجات، ويعدّل الملف في مكانه، ويعرض الخطوات التالية التي ستُعاد، ثم يوافق. تصبح «حسّن التعليق الصوتي» طلبًا واحدًا.

- [دليل النمط اليدوي](https://video.lichuanyang.top/ar/guides/manual-mode)

## الفرق بين الثلاثة

- AGENTS.md — لتعديل شيفرة هذا المشروع
- حزمة المهارات — لتشغيل هذا المشروع
- هذه الصفحة — الملخّص المرجعي الذي يستشهد به الموقع

## ابدأ الآن

الوكيل غير إلزامي: استوديو الويب لا يحتاج تثبيتًا، والنسخة المستضافة ذاتيًا هي الأكمل.

- [دليل الاستضافة الذاتية](https://video.lichuanyang.top/ar/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/ar/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/ar/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top