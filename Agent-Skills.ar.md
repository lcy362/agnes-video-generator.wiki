> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# دع وكيل ذكاء اصطناعي يدير هذا المشروع

ثبّت مهارة واحدة، ثم صف النتيجة التي تريدها فقط

هذه المهارة مستقلة: تثبّت الخدمة بنفسها، وتنتج الفيديو، وتكتشف سبب الفشل؛ وهذا المشروع مجرد المحرك الذي تديره. لا تحتاج إلى استنساخ هذا المستودع أو حفظ أي أمر.

> 📖 **Official page:** [دع وكيل ذكاء اصطناعي يدير هذا المشروع](https://video.lichuanyang.top/ar/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/ar/guides/agent-skills

## ما تفعله: حلقة واحدة

- التثبيت: فحص البيئة، أخذ الموافقة، تثبيت الخدمة في `~/.agnes-video`، تشغيلها والتحقق منها
- الإنشاء: اختيار خط المعالجة، استلام مفتاح API بأمان، إرسال المهمة وإبلاغ التقدم
- التسليم: نسخ الملف إلى مجلد المخرجات وإبلاغ المسار والمدة والدقة
- التشخيص: عند الفشل، جمع الأدلة وتصنيفها: تهيئة أم سعة المنبع أم عيب حقيقي
- الإصلاح: بعد موافقتك، إصلاح عيب صغير، وتشغيل الفحص المسبق، وفتح طلب دمج

## التثبيت: أمران

**مستحسن: التثبيت عبر flint**

flint مدير مهارات مفتوح المصدر يعمل محلياً أولاً: سجّل هذه المهارة مرة واحدة ووزّعها إلى أي مجلد وكيل أو مشروع. يقرأ المصادر المحلية فقط ولا يستنسخ نيابة عنك، لذا المصدر الذي تسجله هو المجلد الذي استنسخته أعلاه. مجاني ومفتوح المصدر، والنجمة مرحّب بها.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**الوكيل يثبّت الخدمة بنفسه**

تثبّت المهارة الخدمة وتشغّلها عند الحاجة، فلا حاجة لاستنساخ أي شيء أولاً. تبقى بيئة التشغيل والتهيئة والفيديوهات الجاهزة في جذر بيانات واحد، ولن تُثبَّت أي أشياء في المرات التالية.

**أو: النسخ يدويًا (بدون flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

المهارة نفسها مجرد مجلد عادي: انسخه إلى .agents/skills/ في المشروع (أي وكيل يقرأ ذلك المجلد يستطيع استخدامه). الثمن: تكرار ذلك لكل مشروع ولكل وكيل جديد.

## بعد التثبيت، اطلب النتائج

- فشلت مهمتي — اكتشف السبب وأخبرني إن كان يستحق الإصلاح.
- جاء الفيديو الإبداعي بلا صوت. أريد تعليقًا صوتيًا وترجمات — اضبطها وشغّلها.
- خُذ مهمتي المكتملة، وحسّن أوامر لوحة القصة، ثم أعد إنشاء المتأثر فقط.

- [مستودع المهارات](https://github.com/lcy362/agnes-video-generator-skills)
- [الدليل الكامل (وثائق المستودع)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## حيث يفيد الوكيل أكثر: النمط اليدوي

يوقف النمط اليدوي خط الإنتاج عند نقطة تحقق: يقرأ الوكيل بيان المخرجات، ويعدّل الملف في مكانه، ويعرض الخطوات التالية التي ستُعاد، ثم يوافق. تصبح «حسّن التعليق الصوتي» طلبًا واحدًا.

- [دليل النمط اليدوي](https://video.lichuanyang.top/ar/guides/manual-mode)

## ابدأ الآن

الوكيل غير إلزامي: استوديو الويب لا يحتاج تثبيتًا، والنسخة المستضافة ذاتيًا هي الأكمل.

- [دليل الاستضافة الذاتية](https://video.lichuanyang.top/ar/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/ar/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/ar/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top