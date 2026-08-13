> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.fa)

> ⚠️ **এই পৃষ্ঠাটি স্থানান্তরিত হয়েছে। অফিসিয়াল ওয়েবসাইট এখন এই বিষয়বস্তু এখানে সরবরাহ করে:** [Agnes AI ভিডিও মডেল ওভারভিউ](https://video.lichuanyang.top/bn/api-docs)。对应 wiki 页面：[[API-Docs.bn]]。
> 🔗 **New official page:** https://video.lichuanyang.top/bn/api-docs

# Agnes AI ভিডিও মডেল ওভারভিউ

একবারে অ্যাগনেস ভিডিও মডেলের সমস্ত ক্ষমতা দেখুন: মূল ফাংশন থেকে সংস্করণ বিবর্তন পর্যন্ত, এই নিবন্ধটি যথেষ্ট

## Agnes কী?

Agnes হল বিনামূল্যে এবং উন্মুক্ত ভিডিও জেনারেশন AI মডেলের একটি সিরিজ যা টেক্সট-টু-ভিডিও এবং ইমেজ-টু-ভিডিওর মতো একাধিক মোড সমর্থন করে । মডেলটি ক্লাউডে অনুমান করা হয় এবং ব্যবহারকারীরা উচ্চ-পারফরম্যান্স গ্রাফিক্স কার্ড ব্যবহার না করেই পেশাদার-গ্রেডের AI ভিডিও পেতে পারেন । Agnes ওপেন সোর্স সম্প্রদায় দ্বারা চালিত হয় এবং v1-এর মৌলিক ভিনসেন্ট ভিডিও থেকে শুরু করে v3-এর জটিল দৃশ্যের বর্ণনা এবং বহুভাষিক বর্ণনা পর্যন্ত, ক্ষমতার সীমানা প্রসারিত হচ্ছে ।

## মূল ক্ষমতা

- **টেক্সট-টু-ভিডিও** — টেক্সট বর্ণনা ইনপুট দিন এবং মডেল সংশ্লিষ্ট ভিডিও দৃশ্য তৈরি করে। চীনা ও ইংরেজি প্রম্পট সাপোর্ট করে, ডিউরেশন (৩-৩০ সেকেন্ড), রেজোলিউশন (৭২০p-১০৮০p) ও স্টাইল (সিনেমাটিক/অ্যানিমে/রিয়েলিস্টিক) সামঞ্জস্যযোগ্য।
- **ইমেজ-টু-ভিডিও** — শুরুর ফ্রেম হিসেবে একটি ইমেজ আপলোড করুন এবং মডেল ইমেজের কনটেন্ট ও স্টাইলের ভিত্তিতে ভিডিও তৈরি করে। প্রোডাক্ট ডেমো, লোগো অ্যানিমেশন ও নির্ভুল প্রথম-ফ্রেম নিয়ন্ত্রণ প্রয়োজন এমন দৃশ্যের জন্য আদর্শ।
- **AI TTS ভয়েসওভার** — আপনার ভিডিওর জন্য স্বয়ংক্রিয়ভাবে মাল্টিলিঙ্গুয়াল ভয়েসওভার তৈরি করুন। চীনা, ইংরেজি, জাপানি, কোরিয়ান সহ ১৩+ ভাষা সাপোর্ট করে। অতিরিক্ত খরচ ছাড়াই স্বাভাবিক-শব্দের ভয়েস।
- **অটো সাবটাইটেল** — ভয়েসওভারের ভাষার ভিত্তিতে সময়-সারিবদ্ধ সাবটাইটেল স্বয়ংক্রিয়ভাবে তৈরি করুন। কাস্টমাইজযোগ্য সাবটাইটেল স্টাইল ও অবস্থান, SRT এক্সপোর্ট সাপোর্ট-সহ।

## মডেল ভার্সন

| ভার্সন | রিলিজের তারিখ | মূল উন্নতি | স্ট্যাটাস |
| --- | --- | --- | --- |
| Agnes v1 | ২০২৪ Q1 | মৌলিক টেক্সট-টু-ভিডিও, ৩-১০ সেকেন্ড, নির্দিষ্ট স্টাইল | আর্কাইভড |
| Agnes v2 | ২০২৪ Q3 | ইমেজ-টু-ভিডিও যোগ হয়েছে, মাল্টি-স্টাইল সাপোর্ট, নির্বাচনযোগ্য রেজোলিউশন | উপলব্ধ |
| Agnes v3 | ২০২৫ Q1 | জটিল দৃশ্য বর্ণনা, মাল্টিলিঙ্গুয়াল TTS, অটো সাবটাইটেল, ৩০ সেকেন্ড পর্যন্ত সম্প্রসারিত | সুপারিশকৃত |

## কীভাবে অ্যাক্সেস করবেন

Agnes মডেল কল করার তিনটি উপায় আছে:

- সরাসরি REST API — সবচেয়ে নমনীয়, নিজের অ্যাপ্লিকেশনে ইন্টিগ্রেট করতে চাওয়া ডেভেলপারদের জন্য আদর্শ
- Agnes Video Generator ওপেন সোর্স টুল — কোড-ফ্রি GUI, এক-ক্লিক জেনারেশন
- Agnes ক্লাউড প্ল্যাটফর্ম — অনলাইন ওয়েব ইন্টারফেস, সাইন আপ করে ব্যবহার শুরু করুন

## Official Resources

- Official page: https://video.lichuanyang.top/bn/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top