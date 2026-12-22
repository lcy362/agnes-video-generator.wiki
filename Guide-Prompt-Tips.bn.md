> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fa)

# পাঁচটি মোডের জন্য Prompt লেখার নিয়ম

টেক্সট-টু-ভিডিও, ক্রিয়েটিভ লং ভিডিও, ম্যানুস্ক্রিপ্ট ভিডিও, কবিতা ভিডিও এবং ডিজিটাল উপস্থাপক — প্রতিটি মোডের আলাদা পদ্ধতি

প্রম্পট শব্দগুলি লেখার আগে, আপনি কোন মোডটি ব্যবহার করতে চান তা স্পষ্টভাবে চিন্তা করুন: ভিনসেন্ট ভিডিও (একক বিবরণ, বিষয়টি লক করার জন্য রেফারেন্স ছবিও সংযুক্ত করা যেতে পারে), সৃজনশীল দীর্ঘ ভিডিও (গল্পের লাইন + দৃশ্যের তালিকা), পাণ্ডুলিপি দীর্ঘ ভিডিও (সম্পূর্ণ পাণ্ডুলিপি স্বয়ংক্রিয়ভাবে বিভক্ত), কবিতা ভিডিও (মূল কবিতাকে বাক্য দ্বারা বাক্য বিভক্ত করে ছবি তৈরি করা) বা ডিজিটাল জনসংখ্যা সম্প্রচার (রেফারেন্স ইমেজ + মৌখিক সম্প্রচার পাণ্ডুলিপি, ডাবিং এবং সাবটাইটেল স্বয়ংক্রিয়ভাবে তৈরি হয়, বিস্তারিত জানার জন্য "বর্ণনা এবং সাবটাইটেল" দেখুন) পাঁচটি মোড লেখার প্রত্যেকটির নিজস্ব ফোকাস রয়েছে, তাই আসুন একে একে আলাদা করে আলোচনা করি । সমস্ত মোড সীমাবদ্ধতার একই সেটের সাপেক্ষে: প্রায় 16 অনুরোধ/মিনিট, 720p পর্যন্ত, একক লেন্সের জন্য ৪–১২ সেকেন্ড পর্যন্ত ।

> 📖 **Official page:** [পাঁচটি মোডের জন্য Prompt লেখার নিয়ম](https://video.lichuanyang.top/bn/guides/prompt-tips)
> 🔗 **原文链接：** https://video.lichuanyang.top/bn/guides/prompt-tips

## পাঁচটি মোড, পাঁচটি পদ্ধতি

প্রতিটি মোডে প্রম্পটের ফোকাস আলাদা।

| Mode | What to write | Try an example |
| --- | --- | --- |
| টেক্সট-টু-ভিডিও (এক অনুচ্ছেদ) | এক অনুচ্ছেদে সরাসরি দৃশ্যের বর্ণনা: বিষয়, কাজ, পরিবেশ, আলো। ভয়েসওভার লাইনের মতো লিখুন — এমন শব্দ যা অঙ্কন করা যায়। বিষয় স্থির রাখতে একটি রেফারেন্স ছবি সংযুক্ত করতে পারেন (ইমেজ-টু-ভিডিও)। | উদাহরণ: সহজ টেক্সট ভিডিও |
| ক্রিয়েটিভ লং ভিডিও (মাল্টি-শট) | এক লাইনের গল্প + প্রতিটি সিনের তালিকা: সময়, স্থান, চরিত্র, কাজ, আবহ। মডেল প্রতিটি সিন তৈরি করে জোড়া লাগায়। | উদাহরণ: ক্রিয়েটিভ দীর্ঘ ভিডিও |
| ম্যানুস্ক্রিপ্ট ভিডিও (দীর্ঘ) | পুরো প্রবন্ধ বা স্ক্রিপ্ট সরাসরি দিন: AI পড়ার সময় অনুযায়ী স্বয়ংক্রিয়ভাবে ভাগ করে, প্রতিটি অংশের জন্য ভিজ্যুয়াল তৈরি করে, তারপর অভিন্ন ভয়েসওভার ও সাবটাইটেল যোগ করে জোড়া লাগায়। ব্যাখ্যামূলক ও কোর্স কন্টেন্টের জন্য উপযুক্ত। | উদাহরণ: ম্যানুস্ক্রিপ্ট ভিডিও |
| কবিতা ভিডিও | একটি কবিতা দিন, AI লাইন ধরে ভাগ করে: মূল লাইন পড়া হয় ও সাবটাইটেল হয়, প্রতিটি লাইনের অর্থ অনুযায়ী ছবি তৈরি হয়, শেষে একটি ভাবময় শর্ট ফিল্মে জোড়া লাগে। ক্লাসিক কবিতা ও মুড অ্যানিমেশনের জন্য আদর্শ। | উদাহরণ: কবিতা ভিডিও |
| ডিজিটাল উপস্থাপক | রেফারেন্স মুখ + পাঠ করা স্ক্রিপ্ট। চেহারা ছবি নির্ধারণ করে, সুর স্ক্রিপ্ট নির্ধারণ করে; ভয়েসওভার ও সাবটাইটেল স্বয়ংক্রিয়। শিক্ষা ও সংবাদের জন্য। | উদাহরণ: উপস্থাপক |

## সাধারণ লেখার নিয়ম

**নির্দিষ্ট করে লিখুন**

অমূর্ত শব্দকে আঁকা যায় এমন ছবিতে রূপান্তর করুন। «সুন্দরী নর্তকী» নয়, বরং «বৃষ্টিতে ভেজা প্ল্যাটফর্মে লাল জামায় ঘুরতে থাকা মেয়ে»।

**এক বাক্যে এক দৃশ্য**

দাঁড়ি ও সেমিকোলন দিয়ে দৃশ্য এবং গতি ভাগ করুন; এক বাক্যে একটি কাজ। তিনটি ঘটনা এক বাক্যে এড়ান।

**আলো ও কোণ লিখুন**

আলোর দিক, কনট্রাস্ট, গভীরতা ও কোণ লিখুন (উষ্ণ ব্যাকলাইট, কম গভীরতা, হ্যান্ডহেল্ড)। আলো ঠিক হলে মান বেড়ে যায়।

**প্রথম লাইনে শৈলী স্থির**

শুরুতে পুরো ভিডিওর শৈলী এক বাক্যে ঠিক করুন: সাইবারপাঙ্ক নিয়ন, জলরং, ইত্যাদি। শৈলী স্থির হলে পরের দৃশ্যও সামঞ্জস্যপূর্ণ।

## সাধারণ ভুল

- **এক প্রম্পটে অনেক দৃশ্য** — «বিস্ফোরণ + ধাওয়া + প্রেম» এক বাক্যে — মডেল এলোমেলো কিছু বেছে নিয়ে দৃশ্য নষ্ট করে। একবারে একটি দৃশ্য লিখুন।
- **শুধু বিশেষণ** — «সুন্দর, চমৎকার» প্রশংসা, আদেশ নয়। এগুলোকে আলো, কম্পোজিশন, অ্যাকশন ও ফ্রেমে রূপান্তর করুন।
- **বিষয়ের ধারাবাহিকতা ভুলা** — প্রতি দৃশ্যে মুখ বদলানো মানে বিষয় ধরে রাখা হয়নি। রেফারেন্স ছবি দিন বা বৈশিষ্ট্যগুলো বারবার লিখুন।

## Demo-তে চেষ্টা করুন

নিয়ম অনুযায়ী একটি লাইন লিখে Demo-তে দিন — সঙ্গে সঙ্গে তৈরি হবে। বিনামূল্যে।

- [ওয়েব সংস্করণ](https://video.lichuanyang.top/bn/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/bn/guides/prompt-tips
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top