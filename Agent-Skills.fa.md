> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# بگذارید یک عامل هوش مصنوعی این پروژه را اداره کند

یک مهارت نصب کنید، سپس فقط نتیجه دلخواه را بگویید

این مهارت مستقل است: خودش سرویس را نصب می‌کند، ویدیو می‌سازد و علت خطا را پیدا می‌کند؛ این پروژه فقط موتوری است که آن را می‌راند. لازم نیست این مخزن را کلون کنید یا دستوری را به خاطر بسپارید.

> 📖 **Official page:** [بگذارید یک عامل هوش مصنوعی این پروژه را اداره کند](https://video.lichuanyang.top/fa/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/fa/guides/agent-skills

## چه می‌کند: یک چرخه

- نصب: بررسی محیط، گرفتن تأیید، نصب سرویس در `~/.agnes-video`، راه‌اندازی و راستی‌آزمایی
- ساخت: انتخاب خط پردازش، دریافت ایمن کلید API، ارسال وظیفه و گزارش پیشرفت
- تحویل: کپی فایل به پوشه خروجی و گزارش مسیر، مدت و تفکیک
- تشخیص: در صورت خطا، جمع‌آوری شواهد و تشخیص اینکه تنظیمات، ظرفیت بالادست یا نقص واقعی است
- اصلاح: پس از تأیید شما، رفع یک نقص کوچک، اجرای پیش‌بررسی و باز کردن PR

## نصب: دو دستور

**توصیه‌شده: نصب با flint**

flint یک مدیر مهارت محلی‌محور و متن‌باز است: این مهارت را یک‌بار ثبت کنید و در هر پوشه ایجنت یا پروژه توزیع کنید. فقط منابع محلی را می‌خواند و هرگز به‌جای شما کلون نمی‌کند، بنابراین منبعی که ثبت می‌کنید همان پوشه‌ای است که بالا کلون کردید. رایگان و متن‌باز؛ ستاره خوش‌آمد است.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**ایجنت خود سرویس را نصب می‌کند**

مهارت سرویس را در صورت نیاز نصب و اجرا می‌کند، بنابراین نیازی به کلون از قبل نیست. محیط اجرا، تنظیمات و ویدیوهای آماده در یک ریشه داده می‌مانند و اجراهای بعدی چیزی نصب نمی‌کنند.

**یا: کپی دستی (بدون flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

همان مهارت فقط یک پوشه معمولی است: آن را در .agents/skills/ پروژه کپی کنید (هر ایجنتی که آن پوشه را بخواند می‌تواند استفاده کند). هزینه: تکرار برای هر پروژه و هر ایجنت جدید.

## پس از نصب، نتیجه بخواهید

- کار من شکست خورد — علت را پیدا کن و بگو ارزش تعمیر دارد یا نه.
- ویدیوی خلاق بدون صدا بیرون آمد. روایت و زیرنویس می‌خواهم — تنظیم کن و اجرا کن.
- کار تمام‌شده‌ام را بردار، پرامپت‌های استوری‌بورد را بهبود بده، سپس فقط بخش متأثر را دوباره بساز.

- [مخزن مهارت‌ها](https://github.com/lcy362/agnes-video-generator-skills)
- [راهنمای کامل (مستندات مخزن)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## جایی که عامل بیشترین کمک را می‌کند: حالت دستی

حالت دستی خط تولید را در یک نقطهٔ بازبینی متوقف می‌کند: عامل مانیفست مصنوعات را می‌خواند، فایل را همان‌جا ویرایش می‌کند، نشان می‌دهد کدام مراحل پایین‌دستی دوباره اجرا می‌شوند و سپس تأیید می‌کند. «روایت را صیقل بده» به یک درخواست تبدیل می‌شود.

- [راهنمای حالت دستی](https://video.lichuanyang.top/fa/guides/manual-mode)

## همین حالا شروع کنید

عامل الزامی نیست: استودیوی وب نیازی به نصب ندارد و نسخهٔ میزبانی‌شدهٔ شخصی کامل‌ترین است.

- [راهنمای میزبانی شخصی](https://video.lichuanyang.top/fa/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/fa/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/fa/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top