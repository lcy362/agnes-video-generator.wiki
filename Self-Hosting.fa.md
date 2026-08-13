> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fa)

# آموزش استقرار خودمیزبان — 4 روش اجرای رایگان تولیدکننده ویدئوی هوش مصنوعی

Agnes Video Generator را روی کامپیوتر یا سرور خودتان اجرا کنید: دستی، Docker، npm یا AI Agent — هر کدام را انتخاب کنید؛ کاملاً رایگان و بدون نیاز به GPU.

> 📖 **Official page:** [آموزش استقرار خودمیزبان — 4 روش اجرای رایگان تولیدکننده ویدئوی هوش مصنوعی](https://video.lichuanyang.top/fa/guides/self-hosting)
> 🔗 **原文链接：** https://video.lichuanyang.top/fa/guides/self-hosting

## نیازمندی‌های محیط

پیش از استقرار مطمئن شوید دستگاه شما این شرایط را دارد (با انتخاب روش Docker می‌توانید این بخش را رد کنید؛ همه وابستگی‌ها داخل ایمیج گنجانده شده‌اند):

- Python 3.10+ (برای روش دستی و npm الزامی است)
- ffmpeg (فقط روش دستی لازم است؛ Docker و npm آن را دارند)
- Node.js 18+ (فقط روش npm لازم است)
- Git (برای کلون کردن مخزن)
- بدون نیاز به GPU و حافظه زیاد — همه محاسبات هوش مصنوعی در ابر انجام می‌شود؛ یک لپ‌تاپ معمولی کافی است

## چهار روش استقرار

یکی را انتخاب کنید تا سرویس راه بیفتد؛ در مرورگر http://localhost:8765 باز کنید و استفاده کنید.

### روش A: استقرار دستی (start.sh)

سنتی‌ترین روش؛ مناسب کسانی که می‌خواهند بدانند هر مرحله چه اتفاقی می‌افتد.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
./start.sh
```

اسکریپت به‌طور خودکار محیط مجازی می‌سازد، وابستگی‌ها را نصب می‌کند و مرورگر را باز می‌کند. راه‌اندازی دستی: python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python server.py

### روش B: استقرار Docker

بدون نصب Python و ffmpeg؛ با یک دستور شروع می‌شود؛ ایمیج همزمان روی GHCR و Docker Hub منتشر می‌شود و از linux/amd64 و linux/arm64 پشتیبانی می‌کند.

```bash
docker run -d -p 8765:8765 \
  -e AGNES_API_KEY=<کلید-شما> \
  -v ~/agnes-data/working:/app/.working_dir \
  -v ~/agnes-data/config:/app/.agnes_config \
  ghcr.io/lcy362/free-short-video:latest
```

کاربران Docker Hub نام ایمیج را به lcy362/free-short-video:latest تغییر دهند. حتماً هر دو دایرکتوری داده را mount کنید؛ در غیر این صورت پس از بازسازی کانتینر، ویدئوها و تنظیمات از بین می‌روند. در PowerShell کاراکتر ادامه خط \ را با بکتیک ` جایگزین کنید.

### روش C: استقرار npm (CLI)

با یک دستور کل سرویس راه می‌افتد — بدون کلون کردن کد، بدون ساخت دستی محیط؛ ffmpeg به‌طور خودکار همراه است.

```bash
npx free-short-video
# یا پس از نصب سراسری اجرا کنید: free-short-video (نام کوتاه: fsv)
AGNES_API_KEY=<کلید-شما> npx free-short-video
```

پارامترهای قابل استفاده: --port <n> برای تعیین پورت، --host 0.0.0.0 برای دسترسی در شبکه محلی و --no-open برای باز نکردن خودکار مرورگر. اولین اجرا به‌طور خودکار محیط مجازی می‌سازد و وابستگی‌ها را نصب می‌کند.

### روش D: استقرار کمکی با AI Agent

پروژه مخصوص دستیارهای برنامه‌نویسی هوش مصنوعی طراحی شده؛ استقرار را به Agent بسپارید تا خودکار انجام شود.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
# سپس به AI Agent خود بگویید:
"AGENTS.md این پروژه را بخوان، وابستگی‌ها را نصب کن، کلید API را پیکربندی کن و سرویس را راه‌اندازی کن."
```

پروژه شامل راهنمای استقرار AGENTS.md و چک‌لیست تأیید چهارلایه است؛ Agent همه موارد را بررسی و نتیجه را گزارش می‌کند.

## نشانه‌های موفقیت استقرار

- مرورگر به‌طور خودکار باز می‌شود (یا خودتان وارد شوید) http://localhost:8765 و رابط Agnes Video Generator را ببینید — یعنی موفق
- کلید رایگان API خود را در بالای صفحه بچسبانید و تولید را شروع کنید
- مرجع زمان تولید: ویدئوی ساده حدود 1 تا 3 دقیقه، ویدئوی خلاقانه بلند (5 صحنه) حدود 10 تا 20 دقیقه

## نکات استفاده

- ادامه از نقطه قطع: پس از قطع شدن سرویس و راه‌اندازی دوباره، در فهرست وظایف روی «ادامه» وظیفه ناتمام کلیک کنید تا از همان نقطه ادامه یابد
- دایرکتوری خروجی: همه محصولات در .working_dir/{timestamp}_{task_id}/ ذخیره می‌شوند؛ final_video.mp4 ویدئوی نهایی است (شامل نریشن و زیرنویس)
- اشغال پورت: اگر پورت 8765 اشغال است، در macOS/Linux اجرا کنید: lsof -ti:8765 | xargs kill؛ در Windows با netstat -ano | findstr :8765 شناسه فرایند را پیدا کنید و سپس taskkill
- محدودیت 16 بار فراخوانی API در دقیقه وجود دارد — این محدودیت سرعت برای رایگان ماندن است، نه کندی کامپیوتر شما

## نمی‌خواهید نصب کنید؟

وب‌سایت رسمی را باز کنید و به‌صورت آنلاین رایگان امتحان کنید — بدون هیچ نصب.

[تجربه آنلاین ←](https://video.lichuanyang.top)

## Official Resources

- Official page: https://video.lichuanyang.top/fa/guides/self-hosting
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top