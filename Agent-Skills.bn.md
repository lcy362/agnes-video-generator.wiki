> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# AI এজেন্ট দিয়ে এই প্রকল্প চালান

"এজেন্ট প্রকল্প পড়বে" থেকে "প্রতিটি এজেন্টে একই স্কিল-সেট" — তিনটি স্তর

এই প্রকল্পে AI কোডিং সহায়কদের জন্য লেখা AGENTS.md আছে: শুধু সেই একটি নথি পড়েই এজেন্ট প্রকল্প ইনস্টল করতে, ভিডিও বানাতে এবং ব্যর্থতার কারণ খুঁজে বের করতে পারে। "আগে শেখা" ধাপটি বাদ দিতে চান? স্কিল-সেট ইনস্টল করুন। একাধিক এজেন্ট বদলে বদলে ব্যবহার করেন? তৃতীয় স্তর আছে।

> 📖 **Official page:** [AI এজেন্ট দিয়ে এই প্রকল্প চালান](https://video.lichuanyang.top/bn/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/bn/guides/agent-skills

## তিনটি স্তর

### 1. স্তর ১: এজেন্টকে এই রিপোজিটরির দিকে নির্দেশ করুন

রিপোজিটরিতে AGENTS.md আছে যাতে রয়েছে পরিবেশের প্রয়োজনীয়তা, চার স্তরের ডিপ্লয় যাচাই-তালিকা এবং সাধারণ নিয়ম (লগ প্রিফিক্স, রিট্রাই মডেল, i18n নিয়ম)। ক্লোন করে নিচের বাক্যটি আপনার এজেন্টকে দিন।

> এই প্রকল্পের AGENTS.md পড়ো, নির্ভরতা ইনস্টল করো, API কী সেট করো, তারপর সার্ভার চালু করো।

> ডিপ্লয় যাচাই পরীক্ষাগুলো চালাও।

সীমাবদ্ধতা: AGENTS.md রিপোজিটরিতে থাকে, তাই এজেন্টকে তা পড়ার সুযোগ থাকতে হবে — এবং এটি কোড বদলানো ও প্রকল্প পরিচালনা দুটোই কভার করে।

### 2. স্তর ২: স্কিল-সেট ইনস্টল করুন

স্কিল-সেট দৈনন্দিন কাজগুলো তিনটি প্রস্তুত স্কিলে গুছিয়ে দেয়, ফলে এজেন্টকে প্রকল্প আগে থেকে বুঝতে হয় না। এতে কেবল নথি ও ছোট স্ক্রিপ্ট আছে — সার্ভিস কোড নেই, কোনো কী এর মধ্য দিয়ে যায় না।

**তিনটি স্কিল**

- ব্যবহার: ডিপ্লয়, মোড নির্বাচন, টাস্ক জমা ও পর্যবেক্ষণ, ম্যানুয়াল মোড চেকপয়েন্টে আর্টিফ্যাক্ট সম্পাদনা
- সমস্যা সমাধান: ব্যর্থতার আসল কারণ এবং তা ঠিক করা উচিত কি না
- অবদান: কোড বদলে PR কে CI দিয়ে পাস করানো

**প্রস্তাবিত: flint দিয়ে ইনস্টল করুন**

flint একটি লোকাল-প্রথম, ওপেন সোর্স স্কিল ম্যানেজার: স্কিল এক জায়গায় রাখুন, একবার নিবন্ধন করুন, তারপর যেকোনো এজেন্ট বা প্রকল্প ডিরেক্টরিতে ছড়িয়ে দিন। এটি কেবল স্থানীয় সোর্স পড়ে এবং আপনার হয়ে clone করে না — নিবন্ধন করতে হবে উপরে clone করা ডিরেক্টরিটি। ফ্রি ও ওপেন সোর্স, Star দিলে খুশি হব।

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory
```

**অথবা: হাতে কপি করুন (flint ছাড়া)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

একই স্কিলগুলো সাধারণ ডিরেক্টরি — প্রকল্পের .agents/skills/ এ কপি করুন (সে ডিরেক্টরি পড়ে এমন যেকোনো এজেন্ট)। দাম: প্রতিটি প্রকল্প ও নতুন এজেন্টে আবার করতে হয়।

**ইনস্টলের পরে ফলাফল চান**

- আমার টাস্ক ব্যর্থ হয়েছে — কারণ খুঁজে বের করো এবং ঠিক করা উচিত কি না জানাও।
- ক্রিয়েটিভ ভিডিও শব্দ ছাড়া এসেছে। আমি বর্ণনা ও সাবটাইটেল চাই — সেট করো এবং চালাও।
- আমার শেষ হওয়া টাস্কটি নাও, স্টোরিবোর্ড প্রম্পট উন্নত করো, তারপর কেবল প্রভাবিত অংশ আবার তৈরি করো।

- [স্কিল রিপোজিটরি](https://github.com/lcy362/agnes-video-generator-skills)
- [সম্পূর্ণ গাইড (রিপোজিটরি নথি)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### 3. স্তর ৩: একটি স্কিল-সেট, সব এজেন্ট

একাধিক এজেন্ট ব্যবহার করলে স্কিল রিপোজিটরিটি flint-এ একবার নিবন্ধন করুন — এটি একটি স্থানীয়-প্রাধান্য স্কিল ম্যানেজার: symlink বা কপির মাধ্যমে আপনার ব্যবহৃত প্রতিটি এজেন্ট ও প্রকল্প ডিরেক্টরিতে স্কিল পৌঁছে দেয়। সবকিছু স্থানীয়ভাবে চলে — ক্লাউড, অ্যাকাউন্ট বা টেলিমেট্রি নেই।

- [Flint](https://github.com/lcy362/flint)

## এজেন্ট যেখানে সবচেয়ে উপকারী: ম্যানুয়াল মোড

ম্যানুয়াল মোড পাইপলাইনকে একটি চেকপয়েন্টে থামায়: এজেন্ট আর্টিফ্যাক্ট ম্যানিফেস্ট পড়ে, ফাইলটি সেখানেই সম্পাদনা করে, কোন পরবর্তী ধাপ আবার চলবে তা দেখায়, তারপর অনুমোদন দেয়। "বর্ণনা ঝালাই করো" একটি অনুরোধেই হয়ে যায়।

- [ম্যানুয়াল মোড গাইড](https://video.lichuanyang.top/bn/guides/manual-mode)

## তিনটির পার্থক্য

- AGENTS.md — এই প্রকল্পের কোড বদলানোর জন্য
- স্কিল-সেট — এই প্রকল্প পরিচালনার জন্য
- এই পৃষ্ঠা — সাইট যে প্রামাণিক সারসংক্ষেপ উল্লেখ করে

## এখনই শুরু করুন

এজেন্ট বাধ্যতামূলক নয়: ওয়েব Studio-তে ইনস্টল লাগে না, আর স্ব-হোস্ট সংস্করণই সবচেয়ে সক্ষম।

- [স্ব-হোস্টিং গাইড](https://video.lichuanyang.top/bn/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/bn/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/bn/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top