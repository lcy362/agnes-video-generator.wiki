> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fa)

# رموز مجانية: طريقتان لاستخدام واجهة نماذج النصوص دون أي تكلفة

اربط نماذج AMD Radeon Cloud وOpenRouter المجانية بمزوّد النصوص في Agnes Video Generator وشغّل كتابة السيناريو بالذكاء الاصطناعي والمطالبات بلا تكلفة

منذ الإصدار 7.0.0 أصبحت طبقة توليد النصوص في Agnes Video Generator تقبل مزوّدين خارجيين. لم تعد كتابة السيناريو بالذكاء الاصطناعي، ولا أوامر المشاهد، ولا تقسيم القصائد، ولا تجزئة المخطوطات، ولا إعادة صياغة أوامر الصور مُلزَمة بالعمل على نموذج Agnes المدمج — يمكنها العمل على نموذج مجاني تعده بنفسك. هناك خياران يستحقان الاستخدام الآن: واجهة النماذج المجانية الرسمية Radeon Cloud من AMD، والنماذج المجانية في OpenRouter التي ينتهي معرّفها بـ `:free`.

> 📖 **Official page:** [رموز مجانية: طريقتان لاستخدام واجهة نماذج النصوص دون أي تكلفة](https://video.lichuanyang.top/ar/guides/free-tokens)
> 🔗 **原文链接：** https://video.lichuanyang.top/ar/guides/free-tokens

## خياران مجانيان

### AMD Radeon Cloud — واجهة النماذج المجانية الرسمية من AMD

بالنسبة لنماذج النصوص نوصي حاليًا بـ AMD Radeon Cloud — واجهة النماذج المجانية الرسمية من AMD. كما ندعم النماذج المجانية من مزوّدين آخرين (النماذج المدفوعة تعمل أيضًا لكنها غير ضرورية).

- كيفية الحصول على المفتاح: سجّل الدخول إلى Token Factory وافتح Public Free Model APIs (يكفي رقم الهاتف أو البريد أو الدخول عبر GitHub — دون بطاقة بنكية).
- اختر البروتوكول المتوافق مع OpenAI واستخدم Base URL أدناه.
- توفّر نقطة النهاية المشتركة المجانية عدة نماذج شائعة (مثل DeepSeek-V4-Flash وQwen3.8-Flash-Next وMiniCPM5-1B)؛ مفتاح واحد يكفي لها جميعًا — راجع القائمة الفعلية في الصفحة.
- ملاحظة: نقطة النهاية المشتركة محدودة لكل مفتاح ولكل IP ولها سقف يومي؛ تناسب التصحيح ومهام النصوص الخفيفة، وليست واجهة إنتاجية عالية التزامن.

**Base URL (بروتوكول متوافق مع OpenAI)**: `https://developer.amd.com.cn/radeon/api/v1`

- [احصل على مفتاح من Token Factory](https://developer.amd.com.cn/radeon/modelapis)

### OpenRouter — بوابة تجميع النماذج المجانية

يجمع OpenRouter نماذج كثير من المزوّدين خلف نقطة نهاية واحدة متوافقة مع OpenAI، وكثير منها له نسخة مجانية: إذا انتهى معرّف النموذج بـ `:free` يمكنك استدعاؤه مجانًا، ومفتاح واحد يكفي لكل النماذج. مفيد عندما تريد نماذج كثيرة دفعة واحدة أو تريد مقارنة أساليب كتابتها.

- كيفية الحصول على المفتاح: سجّل في OpenRouter (يكفي الدخول عبر Google أو GitHub)، ثم أنشئ مفتاح API في صفحة Keys — دون بطاقة بنكية.
- أمثلة على النماذج المجانية: `z-ai/glm-5.2:free` و`qwen/qwen3.8-27b:free` و`google/gemma-4-31b-it:free` و`nvidia/nemotron-3-super-120b-a12b:free` وغيرها؛ القائمة تتغير فراجع قائمة النماذج المجانية الرسمية.
- الحدود: للنسخ المجانية سقف للطلبات في الدقيقة وفي اليوم، ويتحدد مستواها بإجمالي الأرصدة التي اشتراها الحساب سابقًا، ولا تتجاوزها زيادة الحسابات أو المفاتيح؛ وقد يعيد المزوّد الأعلى رمز 429، وحينها تكفي إعادة المحاولة.
- الاستخدام: البروتوكول متوافق مع OpenAI أيضًا، وBase URL أدناه، ويكفي إدخال معرّف النموذج (مع لاحقة `:free`) في قائمة نماذج المزوّد.

**Base URL (بروتوكول متوافق مع OpenAI)**: `https://openrouter.ai/api/v1`

- [أنشئ مفتاحًا في OpenRouter](https://openrouter.ai/keys)

## الربط في نسخة الاستضافة الذاتية

1. 1. احصل على مفتاح مجاني من AMD أو OpenRouter.
2. 2. شغّل نسخة الاستضافة الذاتية 7.0.0 أو أحدث (لا يزال Studio على الويب يستخدم نموذج Agnes للنصوص المدمج ولم يفتح مزوّدين خارجيين بعد).
3. 3. افتح واجهة الويب المحلية (افتراضيًا http://localhost:8765)، واذهب إلى «إدارة المزوّدين» في الإعدادات، ثم اضغط «إضافة مزوّد».
4. 4. اختر البروتوكول المتوافق مع OpenAI، والصق Base URL المقابل ومفتاحك، ثم استخدم «جلب» أو اكتب معرّف النموذج يدويًا؛ احفظ وحوّل نموذج النصوص إلى نموذج ذلك المزوّد.

## أمور يجب تذكّرها

- هذه الإمكانية متاحة حاليًا في نسخة الاستضافة الذاتية فقط (v7.0.0 وأحدث): لا يزال Studio على الويب يستخدم نموذج Agnes للنصوص المدمج وسيُضاف لاحقًا.
- الحصص المجانية محدودة وقد تتغير في أي وقت: جرّب مهمة صغيرة أولًا ثم قرّر إن كنت ستعتمد عليها يوميًا.
- المفاتيح تُحفظ في نسختك المستضافة ذاتيًا (أو متصفحك) فقط ولا تُرفع إلى هذا الموقع — لكن لا تشارك المفتاح علنًا.
- لا توجد بعد بدائل مجانية مناسبة لنماذج الصور والفيديو، لذا لا يمكن إعدادها؛ وإن كنت تعرف نموذجًا جيدًا فافتح Issue أو Discussion على GitHub.

## ابدأ الإنشاء

بعد إعداد نموذج النصوص المجاني، تمر كتابة السيناريو بالذكاء الاصطناعي وأوامر المشاهد وأوامر الصور عبر مزوّدك، ويبقى توليد الفيديو مجانيًا.

- [افتح Studio على الويب](https://video.lichuanyang.top/ar/studio)
- [دليل الاستضافة الذاتية](https://video.lichuanyang.top/ar/guides/self-hosting)

## Official Resources

- Official page: https://video.lichuanyang.top/ar/guides/free-tokens
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top