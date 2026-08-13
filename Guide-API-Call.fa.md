> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fa)

> ⚠️ **این صفحه منتقل شده است. وب‌سایت رسمی اکنون این محتوا را در آدرس زیر ارائه می‌دهد:** [راهنمای API مدل Agnes](https://video.lichuanyang.top/fa/api-docs)。对应 wiki 页面：[[API-Docs.fa]]。
> 🔗 **New official page:** https://video.lichuanyang.top/fa/api-docs

# راهنمای API مدل Agnes

مستقیماً از طریق HTTP با مدل ویدئوی Agnes تماس بگیرید — بدون ابزار شخص ثالث، با مثال‌های کامل پایتون

## پیش‌نیازها

قبل از فراخوانی API به موارد زیر نیاز دارید:

- یک کلید API معتبر Agnes (از پلتفرم ابری Agnes دریافت کنید)
- دانش پایه درخواست HTTP (مثال‌های پایتون ارائه شده، هر زبانی کار می‌کند)

## نقطه پایانی API

احراز هویت — همه درخواست‌های API به احراز هویت Bearer Token در هدر نیاز دارند:

## بدنه درخواست

یک درخواست POST با پارامترهای JSON زیر ارسال کنید:

| پارامتر | نوع | الزامی | توضیحات |
| --- | --- | --- | --- |
| string | string | بله | متن توصیف ویدئو (انگلیسی یا چینی)، پیشنهاد 20-200 کاراکتر |
| number | string | خیر | مدت ویدئو به ثانیه، پیش‌فرض 5، بازه 3-30 |
| string | string | خیر | رزولوشن: 720p / 1080p، پیش‌فرض 1080p |
| string | string | خیر | سبک ویدئو: cinematic / anime / realistic / abstract |
| boolean | string | خیر | تولید نریشن هوش مصنوعی، پیش‌فرض false |
| string | string | خیر | زبان نریشن: zh / en / ja / ko و غیره، نیازمند narration=true |
| boolean | string | خیر | تولید زیرنویس، پیش‌فرض false |

## مثال کامل پایتون

یک مثال کامل پایتون — ارسال وظیفه، بررسی وضعیت، دریافت ویدئو:

نمی‌خواهید کد بنویسید؟ — همه فراخوانی‌های API بالا — احراز هویت، ساخت پارامترها، بررسی وضعیت، تلاش مجدد خطا — قبلاً توسط Agnes Video Generator برای شما انجام شده است. فقط مرورگر را باز کنید، ایده‌تان را بنویسید و با یک کلیک ویدئو تولید کنید. این ساده‌ترین راه استفاده از مدل ویدئوی Agnes است.

## Official Resources

- Official page: https://video.lichuanyang.top/fa/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top