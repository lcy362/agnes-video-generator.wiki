> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# آموزش کامل دریافت رایگان کلید API Agnes AI

همه قابلیت‌های هوش مصنوعی Agnes Video Generator توسط API رایگان Agnes تأمین می‌شود. در 3 دقیقه ثبت‌نام کنید، کلید را بگیرید، به سه روش پیکربندی کنید و با هزینه صفر خلق ویدئوی هوش مصنوعی را شروع کنید.

> 📖 **Official page:** [آموزش کامل دریافت رایگان کلید API Agnes AI](https://video.lichuanyang.top/fa/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/fa/guides/api-key

## مراحل دریافت

1. **صفحه ثبت‌نام را باز کنید**

به platform.agnes-ai.com بروید و با ایمیل ثبت‌نام کنید — کاملاً رایگان و بدون کارت اعتباری.
2. **وارد مدیریت کلید شوید**

پس از ورود، در کنسول گزینه «API Key» یا «مدیریت کلید» را پیدا کنید.
3. **کلید را ایجاد و کپی کنید**

روی ایجاد کلیک کنید و کلید API خود را کپی کنید — یک رشته طولانی از حروف و اعداد؛ حتماً در جای امن نگهداری کنید.
4. **استفاده رایگان را شروع کنید**

کلید را در رابط وب بچسبانید یا به‌عنوان متغیر محیطی تنظیم کنید تا به‌طور نامحدود و رایگان ویدئو تولید کنید. (حداکثر ۱۶ درخواست در دقیقه)

## سه روش پیکربندی

یکی را انتخاب کنید؛ برای مبتدیان روش 1 پیشنهاد می‌شود.

### روش 1: چسباندن در رابط وب (پیشنهادی برای مبتدیان)

پس از راه‌اندازی سرویس، http://localhost:8765 را باز کنید، کلید را در کادر بالای صفحه بچسبانید و ذخیره کنید — بلافاصله اعمال می‌شود.


### روش 2: متغیر محیطی AGNES_API_KEY

مناسب استقرار Docker و سمت سرور؛ کلید در رابط ذخیره نمی‌شود.

```bash
export AGNES_API_KEY="your-api-key"
# یا قبل از دستور راه‌اندازی:
AGNES_API_KEY=<کلید-شما> ./start.sh
```

### روش 3: تنظیم از طریق API

معادل وارد کردن در رابط وب؛ مناسب پیکربندی اسکریپتی.

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## چطور صحت پیکربندی را بررسی کنیم

- بعد از ذخیره، مستقیم تولید ویدئو را شروع کنید؛ اگر کلید اشتباه باشد، هنگام تولید خطای 401 برمی‌گردد.
- موقع چسباندن دقت کنید فضای اضافی کپی نشود؛ فضای اضافی باعث شکست احراز هویت می‌شود.

## بعد از گرفتن کلید کجا می‌توانید استفاده کنید

- Demo آنلاین وب‌سایت رسمی (بدون نصب؛ کلید را بچسبانید و استفاده کنید)
- Agnes Video Generator استقرار محلی (به آموزش استقرار خودمیزبان مراجعه کنید)
- Studio نسخه وب (ترکیب صحنه‌ها در مرورگر)
- فراخوانی مستقیم Agnes API (به مستندات API و راهنمای فراخوانی مراجعه کنید)

## در 3 دقیقه تمام شد؛ همین حالا خلق کنید

بعد از گرفتن کلید، سریع‌ترین راه امتحان، Demo آنلاین وب‌سایت رسمی است — بدون نیاز به نصب هیچ نرم‌افزاری.

[باز کردن Demo آنلاین ←](https://video.lichuanyang.top/fa/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/fa/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top