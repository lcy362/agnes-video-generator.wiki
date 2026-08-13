> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fa)

# সেলফ-হোস্টিং গাইড — ৪ উপায়ে ফ্রিতে AI ভিডিও জেনারেটর চালান

Agnes Video Generator নিজের কম্পিউটার বা সার্ভারে চালান: ম্যানুয়াল, Docker, npm বা AI Agent — যেকোনো একটি বেছে নিন, সম্পূর্ণ ফ্রি, GPU লাগবে না।

> 📖 **Official page:** [সেলফ-হোস্টিং গাইড — ৪ উপায়ে ফ্রিতে AI ভিডিও জেনারেটর চালান](https://video.lichuanyang.top/bn/guides/self-hosting)
> 🔗 **原文链接：** https://video.lichuanyang.top/bn/guides/self-hosting

## পরিবেশের প্রয়োজনীয়তা

ডিপ্লয়ের আগে নিশ্চিত করুন আপনার মেশিন এই প্রয়োজনীয়তা পূরণ করে (Docker বেছে নিলে এটা স্কিপ করুন — ইমেজে সবকিছু বান্ডেল থাকে):

- Python 3.10+ (ম্যানুয়াল ও npm পদ্ধতির জন্য প্রয়োজন)
- ffmpeg (শুধু ম্যানুয়াল পদ্ধতিতে; Docker ও npm এ বান্ডেল থাকে)
- Node.js 18+ (শুধু npm পদ্ধতির জন্য)
- Git (রিপোজিটরি ক্লোন করার জন্য)
- GPU বা বড় RAM-এর দরকার নেই — সব AI হিসাব ক্লাউডে চলে, একটি সাধারণ ল্যাপটপই যথেষ্ট

## চারটি ডিপ্লয়মেন্ট পদ্ধতি

যেকোনো একটি বেছে নিলেই সার্ভিস শুরু; ব্রাউজারে http://localhost:8765 খুলুন।

### পদ্ধতি A: ম্যানুয়াল ডিপ্লয়মেন্ট (start.sh)

সবচেয়ে ঐতিহ্যবাহী উপায় — প্রতিটি ধাপে কী ঘটে দেখতে চাইলে দারুণ।

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
./start.sh
```

স্ক্রিপ্ট স্বয়ংক্রিয়ভাবে ভার্চুয়াল এনভায়রনমেন্ট তৈরি করে, ডিপেন্ডেন্সি ইনস্টল করে এবং ব্রাউজার খোলে। ম্যানুয়াল শুরু: python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python server.py

### পদ্ধতি B: Docker ডিপ্লয়মেন্ট

Python বা ffmpeg ইনস্টল করার দরকার নেই — একটি কমান্ডেই শুরু; linux/amd64 ও linux/arm64-এর জন্য GHCR ও Docker Hub দুই জায়গাতেই ইমেজ প্রকাশিত হয়।

```bash
docker run -d -p 8765:8765 \
  -e AGNES_API_KEY=<your-api-key> \
  -v ~/agnes-data/working:/app/.working_dir \
  -v ~/agnes-data/config:/app/.agnes_config \
  ghcr.io/lcy362/free-short-video:latest
```

Docker Hub ব্যবহারকারীরা: ইমেজের নাম lcy362/free-short-video:latest দিয়ে বদলান। দুটি ডেটা ডিরেক্টরিই সবসময় মাউন্ট করুন, নইলে কন্টেইনার রিক্রিয়েট হলে আপনার ভিডিও ও সেটিংস হারিয়ে যাবে। PowerShell-এ \ লাইন কন্টিনিউয়েশনগুলো ব্যাকটিক ` দিয়ে বদলান।

### পদ্ধতি C: npm ডিপ্লয়মেন্ট (CLI)

একটি কমান্ডেই পুরো সার্ভিস শুরু — ক্লোনিং নেই, ম্যানুয়াল এনভায়রনমেন্ট সেটআপ নেই, ffmpeg স্বয়ংক্রিয়ভাবে বান্ডেল হয়।

```bash
npx free-short-video
# অথবা গ্লোবালি ইনস্টল করে চালান: free-short-video (ছোট অ্যালিয়াস: fsv)
AGNES_API_KEY=<your-api-key> npx free-short-video
```

অপশন: পোর্ট বদলাতে --port <n>, লোকাল নেটওয়ার্ক অ্যাক্সেসের জন্য --host 0.0.0.0, ব্রাউজার অটো-ওপেন বাদ দিতে --no-open। প্রথম রানে স্বয়ংক্রিয়ভাবে ভার্চুয়াল এনভায়রনমেন্ট তৈরি হয় ও ডিপেন্ডেন্সি ইনস্টল হয়।

### পদ্ধতি D: AI Agent সহায়ক ডিপ্লয়মেন্ট

প্রজেক্টটি AI কোডিং অ্যাসিস্ট্যান্টদের জন্য ডিজাইন করা — একটি Agent-কে ডিপ্লয়মেন্টের দায়িত্ব দিন।

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
# তারপর আপনার AI agent-কে বলুন:
"এই প্রজেক্টের AGENTS.md পড়ুন, ডিপেন্ডেন্সি ইনস্টল করুন, API কী কনফিগার করুন এবং সার্ভিস চালু করুন।"
```

প্রজেক্টে একটি AGENTS.md ডিপ্লয়মেন্ট গাইড আছে যাতে চার-স্তরের যাচাইয়ের চেকলিস্ট থাকে যা Agent অনুসরণ করে রিপোর্ট করে।

## ডিপ্লয়মেন্ট কীভাবে যাচাই করবেন

- ব্রাউজার খোলে (অথবা আপনি যান) http://localhost:8765 — Agnes Video Generator UI দেখা মানেই সাফল্য
- পেজের উপরে আপনার ফ্রি API কী পেস্ট করে জেনারেট শুরু করুন
- সময়ের রেফারেন্স: সাধারণ ভিডিও ≈ ১-৩ মিনিট, ক্রিয়েটিভ লং ভিডিও (৫ দৃশ্য) ≈ ১০-২০ মিনিট

## ব্যবহারের টিপস

- রিজিউম: বাধার পরে সার্ভিস রিস্টার্ট করুন এবং টাস্ক তালিকায় অসমাপ্ত টাস্কে 'রিজিউম' ক্লিক করুন
- আউটপুট ডিরেক্টরি: সব আর্টিফ্যাক্ট .working_dir/{timestamp}_{task_id}/-এ থাকে; final_video.mp4 হলো ফাইনাল ভিডিও (ভয়েসওভার ও সাবটাইটেল-সহ)
- পোর্ট ব্যস্ত: পোর্ট 8765 দখল থাকলে macOS/Linux-এ lsof -ti:8765 | xargs kill চালান; Windows-এ netstat -ano | findstr :8765 দিয়ে PID খুঁজে taskkill করুন
- প্রতি মিনিটে ১৬টি API কলের রেট লিমিট আছে — এটাই সার্ভিসকে ফ্রি রাখে; আপনার কম্পিউটার ধীর হওয়ার কারণে নয়

## ইনস্টল করতে চান না?

অফিসিয়াল ওয়েবসাইট খুলে ফ্রিতে অনলাইনে চেষ্টা করুন — ইনস্টলেশনের প্রয়োজন নেই।

[অনলাইনে চেষ্টা করুন →](https://video.lichuanyang.top)

## Official Resources

- Official page: https://video.lichuanyang.top/bn/guides/self-hosting
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top