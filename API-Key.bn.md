> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# ফ্রি Agnes AI API কী পান — সম্পূর্ণ গাইড

Agnes Video Generator-এর প্রতিটি AI ক্ষমতা ফ্রি Agnes API দিয়ে চলে। ৩ মিনিটে রেজিস্টার করুন, তিন উপায়ে কনফিগার করুন, শূন্য খরচে AI ভিডিও তৈরি শুরু করুন।

> 📖 **Official page:** [ফ্রি Agnes AI API কী পান — সম্পূর্ণ গাইড](https://video.lichuanyang.top/bn/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/bn/guides/api-key

## কীভাবে কী পাবেন

1. **সাইন-আপ পেজ খুলুন**

platform.agnes-ai.com-এ যান এবং ইমেইল দিয়ে রেজিস্টার করুন — সম্পূর্ণ ফ্রি, ক্রেডিট কার্ডের প্রয়োজন নেই।
2. **কী ম্যানেজমেন্ট খুলুন**

লগইন করার পর কনসোলে "API Key" বা "Key Management" খুঁজুন।
3. **আপনার কী তৈরি ও কপি করুন**

তৈরি ক্লিক করুন, তারপর আপনার API কী কপি করুন — অক্ষর ও সংখ্যার একটি দীর্ঘ স্ট্রিং। নিরাপদ জায়গায় সংরক্ষণ করুন।
4. **ফ্রিতে ব্যবহার শুরু করুন**

কীটি Web UI-তে পেস্ট করুন বা এনভায়রনমেন্ট ভেরিয়েবল হিসেবে সেট করুন, আর সীমা ছাড়াই ফ্রিতে ভিডিও জেনারেট শুরু করুন। (মিনিটে সর্বোচ্চ ১৬টি API রিকোয়েস্ট)

## কনফিগার করার তিনটি উপায়

যেকোনো একটি বেছে নিন — বিগিনারদের পদ্ধতি ১ দিয়ে শুরু করা উচিত।

### পদ্ধতি ১: Web UI-তে পেস্ট করুন (বিগিনারদের জন্য সুপারিশকৃত)

সার্ভিস শুরু হওয়ার পর http://localhost:8765 খুলুন, পেজের উপরের ইনপুট বক্সে কীটি পেস্ট করে সংরক্ষণ করুন — সঙ্গে সঙ্গে কার্যকর হয়।


### পদ্ধতি ২: এনভায়রনমেন্ট ভেরিয়েবল AGNES_API_KEY

Docker ও সার্ভার ডিপ্লয়মেন্টের জন্য সেরা — কী কখনো UI-তে দেখা যায় না।

```bash
export AGNES_API_KEY="your-api-key"
# অথবা শুরুর কমান্ডের আগে:
AGNES_API_KEY=your-api-key ./start.sh
```

### পদ্ধতি ৩: API দিয়ে সেট করুন

Web UI-তে ভরার সমতুল্য — স্ক্রিপ্টেড কনফিগারেশনের জন্য ভালো।

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## কী সঠিক কাজ করছে কীভাবে যাচাই করবেন

- সংরক্ষণ করে জেনারেট শুরু করুন — কী ভুল হলে জেনারেশন 401 এরর রিটার্ন করে।
- কী-র চারপাশে অতিরিক্ত স্পেস কপি করবেন না; একটি অপ্রয়োজনীয় স্পেস প্রমাণীকরণ ভেঙে দেয়।

## কী কোথায় ব্যবহার করতে পারেন

- অফিসিয়াল ওয়েবসাইটের অনলাইন ডেমো (ইনস্টল নেই — কী পেস্ট করে শুরু করুন)
- লোকালি ডিপ্লয় করা Agnes Video Generator (সেলফ-হোস্টিং গাইড দেখুন)
- ওয়েব-ভিত্তিক Studio (আপনার ব্রাউজারে দৃশ্য সাজান)
- সরাসরি Agnes API কল (API ডক্স ও কল গাইড দেখুন)

## ৩ মিনিটে হয়ে গেল — এখনই তৈরি শুরু করুন

কী পাওয়ার পর চেষ্টা করার দ্রুততম উপায় হলো অফিসিয়াল অনলাইন ডেমো — ইনস্টল করার কোনো সফটওয়্যার নেই।

[অনলাইন ডেমো খুলুন →](https://video.lichuanyang.top/bn/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/bn/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top