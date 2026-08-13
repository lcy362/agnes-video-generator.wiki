> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.fa)

> ⚠️ **این صفحه منتقل شده است. وب‌سایت رسمی اکنون این محتوا را در آدرس زیر ارائه می‌دهد:** [مرور مدل ویدئوی Agnes AI](https://video.lichuanyang.top/fa/api-docs)。对应 wiki 页面：[[API-Docs.fa]]。
> 🔗 **New official page:** https://video.lichuanyang.top/fa/api-docs

# مرور مدل ویدئوی Agnes AI

همه قابلیتهای مدل ویدیویی اگنس را در یک زمان ببینید: از عملکردهای اصلی تا تکامل نسخه ، این مقاله کافی است

## Agnes چیست؟

Agnes مجموعه ای از مدل های هوش مصنوعی تولید ویدیو رایگان و باز است که از چندین حالت مانند متن به ویدیو و تصویر به ویدیو پشتیبانی می کند. این مدل در فضای ابری استدلال می شود و کاربران می توانند ویدیوهای هوش مصنوعی در سطح حرفه ای را بدون استفاده از کارت گرافیک با کارایی بالا دریافت کنند. Agnes توسط جامعه منبع باز هدایت می شود و به طور مداوم تکرار می شود. از ویدیوهای اولیه وینسنت در v1 گرفته تا روایت صحنه پیچیده و روایت چند زبانه در v3 ، مرزهای قابلیت های آن در حال گسترش بوده است.

## قابلیت‌های اصلی

- **متن به ویدئو** — توصیف متنی وارد کنید و مدل صحنه‌های ویدئویی متناظر را تولید می‌کند. پشتیبانی از Promptهای فارسی و انگلیسی، مدت قابل‌تنظیم (3-30 ثانیه)، رزولوشن (720p-1080p) و سبک (سینمایی/انیمه/واقع‌گرایانه).
- **تصویر به ویدئو** — یک تصویر را به‌عنوان فریم شروع آپلود کنید و مدل بر اساس محتوا و سبک تصویر، ویدئو تولید می‌کند. ایده‌آل برای نمایش محصول، انیمیشن لوگو و صحنه‌هایی که به کنترل دقیق فریم اول نیاز دارند.
- **نریشن TTS هوش مصنوعی** — به‌طور خودکار گویندگی چندزبانه برای ویدئوهای شما تولید کنید. پشتیبانی از ۱۳+ زبان از جمله فارسی، انگلیسی، ژاپنی، کر‌ه‌ای و موارد دیگر. صداهای طبیعی بدون هزینه اضافه.
- **زیرنویس خودکار** — به‌طور خودکار زیرنویس‌های هم‌زمان‌شده با زمان بر اساس زبان نریشن تولید کنید. سبک و موقعیت زیرنویس قابل‌سفارشی‌سازی است و خروجی SRT پشتیبانی می‌شود.

## نسخه‌های مدل

| نسخه | تاریخ انتشار | بهبودهای کلیدی | وضعیت |
| --- | --- | --- | --- |
| Agnes v1 | 2024 Q1 | متن به ویدئوی پایه، 3-10 ثانیه، سبک ثابت | بایگانی‌شده |
| Agnes v2 | 2024 Q3 | افزودن تصویر به ویدئو، پشتیبانی چندسبک، رزولوشن قابل‌انتخاب | در دسترس |
| Agnes v3 | 2025 Q1 | روایت صحنه‌های پیچیده، TTS چندزبانه، زیرنویس خودکار، تمدید تا 30 ثانیه | پیشنهادی |

## نحوه دسترسی

سه راه برای فراخوانی مدل Agnes دارید:

- مستقیماً REST API — انعطاف‌پذیرترین روش، ایده‌آل برای توسعه‌دهندگانی که در برنامه‌های خود یکپارچه می‌کنند
- ابزار متن‌باز Agnes Video Generator — رابط گرافیکی بدون کد، تولید با یک کلیک
- پلتفرم ابری Agnes — رابط وب آنلاین، ثبت‌نام کنید و شروع به استفاده کنید

## Official Resources

- Official page: https://video.lichuanyang.top/fa/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top