> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# AI এজেন্ট দিয়ে এই প্রকল্প চালান

একটি স্কিল ইনস্টল করুন, তারপর শুধু কাঙ্ক্ষিত ফলাফল বলুন

এই স্কিল স্বতন্ত্র — এটি নিজেই সার্ভিস ইনস্টল করে, ভিডিও বানায় এবং ব্যর্থতার কারণ খুঁজে বের করে; এই প্রকল্প কেবল সেই ইঞ্জিন যা এটি চালায়। আপনাকে এই রিপোজিটরি clone করতে বা কোনো কমান্ড মুখস্থ করতে হবে না।

> 📖 **Official page:** [AI এজেন্ট দিয়ে এই প্রকল্প চালান](https://video.lichuanyang.top/bn/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/bn/guides/agent-skills

## এটি যা করে: একটি চক্র

- ইনস্টল: পরিবেশ যাচাই, সম্মতি নেওয়া, সার্ভিস `~/.agnes-video`-এ রাখা, চালু ও যাচাই করা
- তৈরি: পাইপলাইন বাছা, নিরাপদে API কী নেওয়া, টাস্ক পাঠানো ও অগ্রগতি জানানো
- সরবরাহ: ফাইল আউটপুট ডিরেক্টরিতে কপি করে পথ, সময়কাল ও রেজোলিউশন জানানো
- নির্ণয়: ব্যর্থ হলে সাক্ষ্য জোগাড় করে কনফিগ, আপস্ট্রিম সক্ষমতা নাকি আসল ত্রুটি তা নির্ধারণ
- সংশোধন: আপনার সম্মতির পর ছোট ত্রুটি সারানো, প্রি-ফ্লাইট চালানো ও PR খোলা

## ইনস্টল: দুটি কমান্ড

**প্রস্তাবিত: flint দিয়ে ইনস্টল করুন**

flint একটি লোকাল-ফার্স্ট, ওপেন সোর্স স্কিল ম্যানেজার: এই স্কিল একবার নিবন্ধন করে যেকোনো এজেন্ট বা প্রকল্প ডিরেক্টরিতে ছড়িয়ে দিন। এটি কেবল লোকাল সোর্স পড়ে এবং আপনার হয়ে clone করে না, তাই নিবন্ধনের সোর্স হলো উপরে clone করা ডিরেক্টরি। বিনামূল্যে ও ওপেন সোর্স; স্টার স্বাগত।

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**এজেন্ট নিজেই সার্ভিস ইনস্টল করে**

স্কিল প্রয়োজনমতো সার্ভিস ইনস্টল ও চালু করে, তাই আগে কিছু clone করতে হয় না। রানটাইম, কনফিগ ও তৈরি ভিডিও একই ডেটা রুটে থাকে, আর পরের বার কিছুই ইনস্টল হয় না।

**অথবা: হাতে কপি করুন (flint ছাড়া)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

একই স্কিল সাধারণ একটি ডিরেক্টরি: প্রকল্পের .agents/skills/-এ কপি করুন (যে এজেন্ট ওই ডিরেক্টরি পড়ে, সে ব্যবহার করতে পারে)। মূল্য: প্রতিটি প্রকল্প ও নতুন এজেন্টের জন্য আবার করতে হয়।

## ইনস্টলের পরে ফলাফল চান

- আমার টাস্ক ব্যর্থ হয়েছে — কারণ খুঁজে বের করো এবং ঠিক করা উচিত কি না জানাও।
- ক্রিয়েটিভ ভিডিও শব্দ ছাড়া এসেছে। আমি বর্ণনা ও সাবটাইটেল চাই — সেট করো এবং চালাও।
- আমার শেষ হওয়া টাস্কটি নাও, স্টোরিবোর্ড প্রম্পট উন্নত করো, তারপর কেবল প্রভাবিত অংশ আবার তৈরি করো।

- [স্কিল রিপোজিটরি](https://github.com/lcy362/agnes-video-generator-skills)
- [সম্পূর্ণ গাইড (রিপোজিটরি নথি)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## এজেন্ট যেখানে সবচেয়ে উপকারী: ম্যানুয়াল মোড

ম্যানুয়াল মোড পাইপলাইনকে একটি চেকপয়েন্টে থামায়: এজেন্ট আর্টিফ্যাক্ট ম্যানিফেস্ট পড়ে, ফাইলটি সেখানেই সম্পাদনা করে, কোন পরবর্তী ধাপ আবার চলবে তা দেখায়, তারপর অনুমোদন দেয়। "বর্ণনা ঝালাই করো" একটি অনুরোধেই হয়ে যায়।

- [ম্যানুয়াল মোড গাইড](https://video.lichuanyang.top/bn/guides/manual-mode)

## এখনই শুরু করুন

এজেন্ট বাধ্যতামূলক নয়: ওয়েব Studio-তে ইনস্টল লাগে না, আর স্ব-হোস্ট সংস্করণই সবচেয়ে সক্ষম।

- [স্ব-হোস্টিং গাইড](https://video.lichuanyang.top/bn/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/bn/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/bn/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top