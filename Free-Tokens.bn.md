> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fa)

# ফ্রি টোকেন: টেক্সট মডেল API ফ্রিতে পাওয়ার দুটি উপায়

AMD Radeon Cloud ও OpenRouter-এর ফ্রি মডেল Agnes Video Generator-এর টেক্সট প্রোভাইডারে যুক্ত করুন এবং শূন্য খরচে AI স্ক্রিনরাইটিং ও প্রম্পট চালান

v7.0.0 থেকে Agnes Video Generator-এর টেক্সট জেনারেশন লেয়ার তৃতীয় পক্ষের প্রোভাইডার গ্রহণ করে। AI স্ক্রিনরাইটিং, সিন প্রম্পট, কবিতা ভাগ করা, পাণ্ডুলিপি সেগমেন্টেশন ও ইমেজ প্রম্পট পুনর্লিখন আর বিল্ট-ইন Agnes মডেলে চলতে বাধ্য নয় — আপনি নিজে সেট করা ফ্রি মডেলে চলতে পারে। এখন দুটি বিকল্প কাজে লাগে: AMD-এর অফিসিয়াল Radeon Cloud ফ্রি মডেল API, এবং OpenRouter-এর ফ্রি মডেল যাদের ID `:free` দিয়ে শেষ হয়।

> 📖 **Official page:** [ফ্রি টোকেন: টেক্সট মডেল API ফ্রিতে পাওয়ার দুটি উপায়](https://video.lichuanyang.top/bn/guides/free-tokens)
> 🔗 **原文链接：** https://video.lichuanyang.top/bn/guides/free-tokens

## দুটি ফ্রি বিকল্প

### AMD Radeon Cloud — AMD-এর অফিসিয়াল ফ্রি মডেল API

টেক্সট মডেলের জন্য আমরা এখন AMD Radeon Cloud সুপারিশ করি — AMD-এর অফিসিয়াল ফ্রি মডেল API। অন্য ভেন্ডরের ফ্রি মডেলও সমর্থিত (পেইড মডেলও চলে, তবে দরকার নেই)।

- key কীভাবে পাবেন: Token Factory-তে লগইন করে Public Free Model APIs খুলুন (ফোন, ইমেল বা GitHub লগইনই যথেষ্ট — কার্ড লাগে না)।
- প্রোটোকলে ‘OpenAI-সামঞ্জস্যপূর্ণ’ বেছে নিন এবং নিচের Base URL ব্যবহার করুন।
- ফ্রি শেয়ার্ড এন্ডপয়েন্টে কয়েকটি জনপ্রিয় মডেল (যেমন DeepSeek-V4-Flash, Qwen3.8-Flash-Next, MiniCPM5-1B) পাওয়া যায়; এক key-তেই সবগুলো চলে — প্রকৃত তালিকা পেজে দেখুন।
- মনে রাখুন: শেয়ার্ড এন্ডপয়েন্ট key ও IP অনুযায়ী সীমিত এবং দৈনিক সীমা আছে; ডিবাগিং ও হালকা টেক্সট কাজের জন্য উপযুক্ত, প্রোডাকশন-মানের উচ্চ-সমবর্তিত API হিসেবে নয়।

**Base URL (OpenAI-সামঞ্জস্যপূর্ণ প্রোটোকল)**: `https://developer.amd.com.cn/radeon/api/v1`

- [Token Factory থেকে key নিন](https://developer.amd.com.cn/radeon/modelapis)

### OpenRouter — ফ্রি মডেল অ্যাগ্রিগেশন গেটওয়ে

OpenRouter অনেক ভেন্ডরের মডেল একটি OpenAI-সামঞ্জস্যপূর্ণ এন্ডপয়েন্টের পিছনে একত্র করে, আর এর অনেকগুলোর ফ্রি ভ্যারিয়েন্ট আছে: মডেল ID `:free` দিয়ে শেষ হলে ফ্রিতে কল করা যায়, এবং এক key সব মডেলের জন্য চলে। একসঙ্গে অনেক মডেল চাইলে বা লেখার ধরন তুলনা করতে চাইলে সুবিধাজনক।

- key কীভাবে পাবেন: OpenRouter-এ রেজিস্টার করুন (Google বা GitHub লগইনই যথেষ্ট), তারপর Keys পেজে API key তৈরি করুন — কার্ড লাগে না।
- ফ্রি মডেলের উদাহরণ: `z-ai/glm-5.2:free`, `qwen/qwen3.8-27b:free`, `google/gemma-4-31b-it:free`, `nvidia/nemotron-3-super-120b-a12b:free` ইত্যাদি; তালিকা সময়ের সঙ্গে বদলায়, তাই অফিসিয়াল ফ্রি মডেল তালিকা দেখুন।
- সীমা: ফ্রি ভ্যারিয়েন্টে প্রতি মিনিট ও প্রতি দিনের রিকোয়েস্ট সীমা আছে, যা অ্যাকাউন্টের মোট কেনা ক্রেডিট অনুযায়ী স্তরভুক্ত, এবং অতিরিক্ত অ্যাকাউন্ট বা key তা এড়াতে পারে না; আপস্ট্রিম প্রোভাইডারও 429 দিতে পারে, তখন আবার চেষ্টা করাই যথেষ্ট।
- ব্যবহার: প্রোটোকলও OpenAI-সামঞ্জস্যপূর্ণ, Base URL নিচে, এবং প্রোভাইডারের মডেল তালিকায় মডেল id (`:free` সাফিক্স সহ) বসালেই হবে।

**Base URL (OpenAI-সামঞ্জস্যপূর্ণ প্রোটোকল)**: `https://openrouter.ai/api/v1`

- [OpenRouter-এ key তৈরি করুন](https://openrouter.ai/keys)

## সেলফ-হোস্টেড সংস্করণে যুক্ত করার ধাপ

1. 1. AMD বা OpenRouter থেকে একটি ফ্রি key নিন।
2. 2. সেলফ-হোস্টেড সংস্করণ 7.0.0 বা নতুন চালান (ওয়েব Studio এখনো বিল্ট-ইন Agnes টেক্সট মডেল ব্যবহার করে এবং তৃতীয় পক্ষের প্রোভাইডার খোলেনি)।
3. 3. লোকাল Web UI (ডিফল্ট http://localhost:8765) খুলে সেটিংসের ‘প্রোভাইডার ম্যানেজমেন্ট’-এ যান এবং ‘প্রোভাইডার যোগ করুন’-এ ক্লিক করুন।
4. 4. ‘OpenAI-সামঞ্জস্যপূর্ণ’ প্রোটোকল বেছে নিন, সংশ্লিষ্ট Base URL ও আপনার key পেস্ট করুন, তারপর ‘আনুন’ দিয়ে মডেল নিন বা মডেল id হাতে লিখুন; সেভ করে টেক্সট মডেল ওই প্রোভাইডারের মডেলে বদলে দিন।

## মনে রাখার বিষয়

- এই সুবিধা এখন শুধু সেলফ-হোস্টেড সংস্করণে (v7.0.0 ও তার পর) আছে: ওয়েব Studio এখনো বিল্ট-ইন Agnes টেক্সট মডেল ব্যবহার করে, পরে যুক্ত হবে।
- ফ্রি কোটা সীমিত এবং যেকোনো সময় বদলাতে পারে: আগে ছোট কাজ দিয়ে দেখুন, পরে ঠিক করুন রোজ এটির উপর নির্ভর করবেন কি না।
- key শুধু আপনার সেলফ-হোস্টেড ইনস্ট্যান্সে (বা ব্রাউজারে) থাকে এবং এই সাইটে আপলোড হয় না — তবে key প্রকাশ্যে শেয়ার করবেন না।
- ইমেজ ও ভিডিও মডেলের জন্য উপযুক্ত ফ্রি বিকল্প এখনো নেই, তাই এগুলো কনফিগার করা যায় না; ভালো মডেল জানলে GitHub Issue বা Discussion খুলুন।

## তৈরি শুরু করুন

ফ্রি টেক্সট মডেল সেট হয়ে গেলে AI স্ক্রিনরাইটিং, সিন প্রম্পট ও ইমেজ প্রম্পট আপনার প্রোভাইডার দিয়েই যাবে, আর ভিডিও তৈরি ফ্রি-ই থাকবে।

- [ওয়েব Studio খুলুন](https://video.lichuanyang.top/bn/studio)
- [সেলফ-হোস্টিং গাইড](https://video.lichuanyang.top/bn/guides/self-hosting)

## Official Resources

- Official page: https://video.lichuanyang.top/bn/guides/free-tokens
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top