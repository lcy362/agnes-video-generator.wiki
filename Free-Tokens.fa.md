> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fa)

# توکن رایگان: دو راه برای استفاده از API مدل‌های متنی بدون هزینه

مدل‌های رایگان AMD Radeon Cloud و OpenRouter را به فراهم‌کننده متن Agnes Video Generator وصل کنید و فیلم‌نامه‌نویسی هوشمند و پرامپت‌ها را بدون هزینه اجرا کنید

از نسخه ۷٫۰٫۰ لایه تولید متن Agnes Video Generator فراهم‌کنندگان بیرونی را می‌پذیرد. فیلم‌نامه‌نویسی هوشمند، پرامپت صحنه، تقسیم شعر، بخش‌بندی دست‌نوشته و بازنویسی پرامپت تصویر دیگر مجبور نیستند روی مدل داخلی Agnes اجرا شوند — می‌توانند روی مدل رایگانی که خودتان تنظیم می‌کنید اجرا شوند. دو گزینه ارزش استفاده دارند: API رسمی مدل‌های رایگان Radeon Cloud از AMD و مدل‌های رایگان OpenRouter که شناسه‌شان با `:free` تمام می‌شود.

> 📖 **Official page:** [توکن رایگان: دو راه برای استفاده از API مدل‌های متنی بدون هزینه](https://video.lichuanyang.top/fa/guides/free-tokens)
> 🔗 **原文链接：** https://video.lichuanyang.top/fa/guides/free-tokens

## دو گزینه رایگان

### AMD Radeon Cloud — API رسمی مدل‌های رایگان AMD

برای مدل‌های متنی فعلاً AMD Radeon Cloud را پیشنهاد می‌کنیم — API رسمی مدل‌های رایگان AMD. مدل‌های رایگان سایر فراهم‌کنندگان هم پشتیبانی می‌شوند (مدل‌های پولی هم کار می‌کنند اما ضرورتی ندارند).

- روش گرفتن کلید: وارد Token Factory شوید و Public Free Model APIs را باز کنید (شماره تلفن، ایمیل یا ورود با GitHub کافی است — کارت بانکی لازم نیست).
- پروتکل «سازگار با OpenAI» را انتخاب کنید و از Base URL زیر استفاده کنید.
- نقطه پایانی مشترک رایگان چند مدل پرکاربرد ارائه می‌دهد (مثلاً DeepSeek-V4-Flash، Qwen3.8-Flash-Next، MiniCPM5-1B)؛ یک کلید برای همه کار می‌کند — فهرست واقعی را در صفحه ببینید.
- نکته: نقطه پایانی مشترک بر اساس کلید و IP محدود است و سقف روزانه دارد؛ برای اشکال‌زدایی و کارهای متنی سبک مناسب است، نه به‌عنوان API تولیدی با هم‌زمانی بالا.

**Base URL (پروتکل سازگار با OpenAI)**: `https://developer.amd.com.cn/radeon/api/v1`

- [گرفتن کلید از Token Factory](https://developer.amd.com.cn/radeon/modelapis)

### OpenRouter — دروازه تجمیع مدل‌های رایگان

OpenRouter مدل‌های بسیاری از فروشندگان را پشت یک نقطه پایانی سازگار با OpenAI جمع می‌کند و بسیاری از آن‌ها نسخه رایگان دارند: اگر شناسه مدل با `:free` تمام شود می‌توانید رایگان فراخوانی کنید، و یک کلید برای همه مدل‌ها کار می‌کند. وقتی چند مدل را یک‌جا می‌خواهید یا می‌خواهید سبک نوشتاری‌شان را مقایسه کنید، کاربردی است.

- روش گرفتن کلید: در OpenRouter ثبت‌نام کنید (ورود با Google یا GitHub کافی است)، سپس در صفحه Keys یک کلید API بسازید — کارت بانکی لازم نیست.
- نمونه مدل‌های رایگان: `z-ai/glm-5.2:free`، `qwen/qwen3.8-27b:free`، `google/gemma-4-31b-it:free`، `nvidia/nemotron-3-super-120b-a12b:free` و موارد دیگر؛ فهرست در طول زمان تغییر می‌کند، پس فهرست رسمی مدل‌های رایگان را ببینید.
- محدودیت‌ها: نسخه‌های رایگان سقف درخواست در دقیقه و در روز دارند که بر اساس مجموع اعتبار خریداری‌شده حساب تعیین می‌شود و ساخت حساب یا کلید بیشتر آن را دور نمی‌زند؛ فراهم‌کننده بالادست هم می‌تواند کد 429 برگرداند که در آن صورت تلاش دوباره کافی است.
- روش استفاده: پروتکل هم سازگار با OpenAI است، Base URL در پایین آمده، و فقط کافی است شناسه مدل (با پسوند `:free`) را در فهرست مدل‌های فراهم‌کننده بگذارید.

**Base URL (پروتکل سازگار با OpenAI)**: `https://openrouter.ai/api/v1`

- [ساخت کلید در OpenRouter](https://openrouter.ai/keys)

## اتصال در نسخه میزبانی‌شده خودتان

1. 1. یک کلید رایگان از AMD یا OpenRouter بگیرید.
2. 2. نسخه میزبانی‌شده خودتان ۷٫۰٫۰ یا جدیدتر را اجرا کنید (Studio وب هنوز از مدل متنی داخلی Agnes استفاده می‌کند و فراهم‌کنندگان بیرونی را باز نکرده است).
3. 3. رابط وب محلی را باز کنید (پیش‌فرض http://localhost:8765)، در تنظیمات به «مدیریت فراهم‌کنندگان» بروید و روی «افزودن فراهم‌کننده» بزنید.
4. 4. پروتکل «سازگار با OpenAI» را انتخاب کنید، Base URL مربوطه و کلیدتان را بچسبانید، سپس «واکشی» را بزنید یا شناسه مدل را دستی بنویسید؛ ذخیره کنید و مدل متنی را به مدل همان فراهم‌کننده تغییر دهید.

## نکاتی که باید به خاطر داشت

- این قابلیت فعلاً فقط در نسخه میزبانی‌شده خودتان (نسخه ۷٫۰٫۰ و بالاتر) وجود دارد: Studio وب همچنان از مدل متنی داخلی Agnes استفاده می‌کند و در انتشارهای بعدی اضافه می‌شود.
- سهمیه رایگان محدود است و هر لحظه ممکن است تغییر کند: اول یک کار کوچک را امتحان کنید، بعد تصمیم بگیرید که هر روز به آن تکیه کنید یا نه.
- کلیدها فقط در نسخه میزبانی‌شده خودتان (یا مرورگرتان) ذخیره می‌شوند و به این سایت آپلود نمی‌شوند — با این حال کلید را عمومی به اشتراک نگذارید.
- برای مدل‌های تصویر و ویدیو هنوز جایگزین رایگان مناسبی پیدا نشده، بنابراین قابل تنظیم نیستند؛ اگر مدل خوبی می‌شناسید، در GitHub یک Issue یا Discussion باز کنید.

## شروع به ساختن کنید

پس از تنظیم مدل متنی رایگان، فیلم‌نامه‌نویسی هوشمند، پرامپت صحنه و پرامپت تصویر از فراهم‌کننده خودتان عبور می‌کند و تولید ویدیو همچنان رایگان است.

- [باز کردن Studio وب](https://video.lichuanyang.top/fa/studio)
- [راهنمای میزبانی شخصی](https://video.lichuanyang.top/fa/guides/self-hosting)

## Official Resources

- Official page: https://video.lichuanyang.top/fa/guides/free-tokens
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top