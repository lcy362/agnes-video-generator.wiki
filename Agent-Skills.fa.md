> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# بگذارید یک عامل هوش مصنوعی این پروژه را اداره کند

از «عامل پروژه را بخواند» تا «یک مجموعه مهارت در همه عامل‌ها» — سه سطح

این پروژه یک AGENTS.md دارد که برای دستیارهای کدنویسی هوش مصنوعی نوشته شده است: با خواندن همین یک سند، عامل می‌تواند پروژه را نصب کند، ویدیو بسازد و علت شکست یک اجرا را پیدا کند. می‌خواهید مرحلهٔ «اول یاد بگیرد» را حذف کنید؟ مجموعه مهارت‌ها را نصب کنید. بین چند عامل جابه‌جا می‌شوید؟ سطح سومی هم هست.

> 📖 **Official page:** [بگذارید یک عامل هوش مصنوعی این پروژه را اداره کند](https://video.lichuanyang.top/fa/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/fa/guides/agent-skills

## سه سطح

### 1. سطح ۱: عامل را به این مخزن نشانه بگیرید

مخزن شامل AGENTS.md است: نیازمندی‌های محیط، چک‌لیست تأیید استقرار در چهار لایه و قراردادهای مشترک (پیشوندهای لاگ، مدل تلاش مجدد، قواعد i18n). آن را کلون کنید و جملهٔ زیر را به عامل خود بدهید.

> فایل AGENTS.md این پروژه را بخوان، وابستگی‌ها را نصب کن، کلید API را تنظیم کن و سرور را اجرا کن.

> بررسی‌های تأیید استقرار را اجرا کن.

محدودیت: AGENTS.md داخل مخزن است، پس عامل باید به آن دسترسی داشته باشد — و هم تغییر کد و هم ادارهٔ پروژه را پوشش می‌دهد.

### 2. سطح ۲: مجموعه مهارت‌ها را نصب کنید

مجموعه مهارت‌ها کارهای روزمره را در سه مهارت آماده جمع می‌کند تا عامل لازم نباشد پروژه را از صفر بشناسد. فقط مستندات و اسکریپت‌های کوچک‌اند — بدون کد سرویس، و هیچ کلیدی از آن‌ها نمی‌گذرد.

**سه مهارت**

- استفاده: استقرار، انتخاب حالت، ارسال و پیگیری کار، ویرایش مصنوعات در نقاط بازبینی حالت دستی
- عیب‌یابی: یافتن علت واقعی شکست و اینکه ارزش تعمیر دارد یا نه
- مشارکت: تغییر کد و عبور دادن PR از CI

**توصیه‌شده: نصب با flint**

flint یک مدیر مهارت محلی و متن‌باز است: مهارت‌ها را در یک جا نگه دارید، یک بار ثبت کنید و به هر پوشهٔ عامل یا پروژه توزیع کنید. فقط منابع محلی را می‌خواند و به‌جای شما clone نمی‌کند — منبعی که ثبت می‌کنید همان پوشه‌ای است که در بالا clone شد. رایگان و متن‌باز؛ ستاره‌دادن شما مایهٔ خوشحالی است.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory
```

**یا: کپی دستی (بدون flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

همان مهارت‌ها پوشه‌های معمولی‌اند — آن‌ها را در .agents/skills/ پروژه کپی کنید (هر عاملی که آن پوشه را بخواند). هزینه‌اش: تکرار برای هر پروژه و هر عامل تازه.

**پس از نصب، نتیجه بخواهید**

- کار من شکست خورد — علت را پیدا کن و بگو ارزش تعمیر دارد یا نه.
- ویدیوی خلاق بدون صدا بیرون آمد. روایت و زیرنویس می‌خواهم — تنظیم کن و اجرا کن.
- کار تمام‌شده‌ام را بردار، پرامپت‌های استوری‌بورد را بهبود بده، سپس فقط بخش متأثر را دوباره بساز.

- [مخزن مهارت‌ها](https://github.com/lcy362/agnes-video-generator-skills)
- [راهنمای کامل (مستندات مخزن)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### 3. سطح ۳: یک مجموعه مهارت، همهٔ عامل‌ها

اگر بین چند عامل جابه‌جا می‌شوید، مخزن مهارت‌ها را یک بار در flint ثبت کنید — یک مدیر مهارت محلی: با symlink یا کپی، مهارت‌ها را به هر پوشهٔ عامل و پروژه‌ای که استفاده می‌کنید می‌رساند. همه‌چیز محلی اجرا می‌شود — بدون ابر، حساب یا تله‌متری.

- [Flint](https://github.com/lcy362/flint)

## جایی که عامل بیشترین کمک را می‌کند: حالت دستی

حالت دستی خط تولید را در یک نقطهٔ بازبینی متوقف می‌کند: عامل مانیفست مصنوعات را می‌خواند، فایل را همان‌جا ویرایش می‌کند، نشان می‌دهد کدام مراحل پایین‌دستی دوباره اجرا می‌شوند و سپس تأیید می‌کند. «روایت را صیقل بده» به یک درخواست تبدیل می‌شود.

- [راهنمای حالت دستی](https://video.lichuanyang.top/fa/guides/manual-mode)

## تفاوت این سه

- AGENTS.md — برای تغییر کد این پروژه
- مجموعه مهارت‌ها — برای ادارهٔ این پروژه
- این صفحه — خلاصهٔ معتبری که سایت به آن ارجاع می‌دهد

## همین حالا شروع کنید

عامل الزامی نیست: استودیوی وب نیازی به نصب ندارد و نسخهٔ میزبانی‌شدهٔ شخصی کامل‌ترین است.

- [راهنمای میزبانی شخصی](https://video.lichuanyang.top/fa/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/fa/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/fa/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top