> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fa)

> ⚠️ **এই পৃষ্ঠাটি স্থানান্তরিত হয়েছে। অফিসিয়াল ওয়েবসাইট এখন এই বিষয়বস্তু এখানে সরবরাহ করে:** [Agnes মডেল API গাইড](https://video.lichuanyang.top/bn/api-docs)。对应 wiki 页面：[[API-Docs.bn]]。
> 🔗 **New official page:** https://video.lichuanyang.top/bn/api-docs

# Agnes মডেল API গাইড

তৃতীয়-পক্ষের টুল ছাড়াই সরাসরি HTTP দিয়ে Agnes ভিডিও মডেল কল করুন — সম্পূর্ণ Python উদাহরণ-সহ

## পূর্বশর্ত

API কল করার আগে আপনার দরকার:

- একটি বৈধ Agnes API কী (Agnes ক্লাউড প্ল্যাটফর্ম থেকে নিন)
- মৌলিক HTTP রিকোয়েস্ট জ্ঞান (Python উদাহরণ দেওয়া আছে, যেকোনো ভাষায় কাজ করে)

## API এন্ডপয়েন্ট

প্রমাণীকরণ — সব API রিকোয়েস্টে হেডারে Bearer Token প্রমাণীকরণ প্রয়োজন:

## রিকোয়েস্ট বডি

নিম্নলিখিত JSON প্যারামিটার-সহ একটি POST রিকোয়েস্ট পাঠান:

| প্যারামিটার | টাইপ | আবশ্যক | বর্ণনা |
| --- | --- | --- | --- |
| string | string | হ্যাঁ | ভিডিও বর্ণনার টেক্সট (ইংরেজি বা চীনা), ২০-২০০ অক্ষর সুপারিশকৃত |
| number | string | না | ভিডিওর ডিউরেশন সেকেন্ডে, ডিফল্ট ৫, সীমা ৩-৩০ |
| string | string | না | রেজোলিউশন: 720p / 1080p, ডিফল্ট 1080p |
| string | string | না | ভিডিও স্টাইল: cinematic / anime / realistic / abstract |
| boolean | string | না | AI ভয়েসওভার তৈরি করুন, ডিফল্ট false |
| string | string | না | ভয়েসওভারের ভাষা: zh / en / ja / ko ইত্যাদি, narration=true প্রয়োজন |
| boolean | string | না | সাবটাইটেল তৈরি করুন, ডিফল্ট false |

## সম্পূর্ণ Python উদাহরণ

একটি সম্পূর্ণ Python উদাহরণ — টাস্ক জমা দিন, স্ট্যাটাস পোল করুন, ভিডিও পান:

কোড লিখতে চান না? — উপরের সব API কল — প্রমাণীকরণ, প্যারামিটার সাজানো, স্ট্যাটাস পোলিং, এরর রিট্রাই — Agnes Video Generator আগে থেকেই আপনার জন্য সামলে নেয়। শুধু ব্রাউজার খুলুন, আপনার আইডিয়া লিখুন, আর এক ক্লিকে ভিডিও জেনারেট করুন। Agnes ভিডিও মডেল ব্যবহারের সবচেয়ে সহজ উপায় এটি।

## Official Resources

- Official page: https://video.lichuanyang.top/bn/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top