> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fa)

# ভয়েসওভার ও সাবটাইটেল: AI ভিডিওতে কণ্ঠ যোগ করা

টকিং-হেড মোডে বিল্ট-ইন TTS ভয়েস ও ঠোঁট সিঙ্ক থাকে; সাধারণ টেক্সট-টু-ভিডিওতে ন্যারেশন ও সাবটাইটেল নিজে যোগ করতে হয়।

শুরু করলেই একটা সাধারণ প্রশ্ন ওঠে: AI তৈরি ভিডিওতে কি স্বয়ংক্রিয়ভাবে ন্যারেশন থাকে? আমাকে কি নিজে সাবটাইটেল যোগ করতে হবে? উত্তরটা নির্ভর করে আপনি কোন জেনারেশন মোড ব্যবহার করছেন তার ওপর। টকিং-হেড মোড মডেলের ভেতরেই ভয়েস ও ঠোঁট সিঙ্ক তৈরি করে। অন্যদিকে সাধারণ টেক্সট-টু-ভিডিও শুধু ভিজ্যুয়াল দেয় — না ন্যারেশন, না সাবটাইটেল। এই গাইড দুটি ক্ষেত্র ও সাবটাইটেল যোগ করার জায়গা বোঝায়।

> 📖 **Official page:** [ভয়েসওভার ও সাবটাইটেল: AI ভিডিওতে কণ্ঠ যোগ করা](https://video.lichuanyang.top/bn/guides/narration-subtitles)
> 🔗 **原文链接：** https://video.lichuanyang.top/bn/guides/narration-subtitles

## টকিং-হেড মোড: একটি রেফারেন্স ইমেজই যথেষ্ট, ন্যারেটেড প্রেজেন্টার ভিডিও পাবেন

টকিং-হেড মোডে একটি ডিজিটাল হিউম্যান রেফারেন্স ইমেজ দিলেই একজন মানুষ কথা বলছেন এমন ভিডিও তৈরি হয়। ন্যারেশন বিল্ট-ইন TTS দিয়ে স্বয়ংক্রিয়ভাবে তৈরি হয়, আর ঠোঁট সিঙ্ক মডেলের ভেতরেই হয় — আলাদা কণ্ঠ রেকর্ড বা হাতে মিলানো লাগে না। মনে রাখবেন: একাধিক চরিত্রের দৃশ্য ও উন্নত মোশন লাইব্রেরি HeyGen, Synthesia বা D-ID-এর মতো বাইরের প্ল্যাটফর্মে পাওয়া যায়, আর এখানকার টকিং-হেড মোডের অংশ নয়।

> 💡 টিপ: একটি প্রেজেন্টার ইমেজ আর বিল্ট-ইন TTS-ই যথেষ্ট — আলাদা কণ্ঠের টুল লাগে না।

## সাধারণ টেক্সট-টু-ভিডিও: ডিফল্টে ন্যারেশন থাকে না

যদি শুধু টেক্সট প্রম্পটকে ভিডিওতে রূপান্তর করেন আর ফ্রেমে কেউ কথা না বলেন, তাহলে ফলাফলে অটো ভয়েসও থাকবে না, সাবটাইটেলও থাকবে না। আপনি শুধু পরিষ্কার ভিজ্যুয়াল পান, আর ন্যারেশন ও সাবটাইটেল নিজেই এডিটিং টুলে সামলাতে হয়। জেনারেশন সীমাও নোট করুন: প্রতি ক্লিপ সর্বোচ্চ ১৫–২০ সেকেন্ড, রেজোলিউশন 720p, আর রেট লিমিট প্রতি মিনিটে ১৬টি রিকোয়েস্ট।

## সাবটাইটেল কীভাবে যোগ করবেন?

সাধারণ টেক্সট-টু-ভিডিও ক্লিপে ক্যাপশন থাকে না: CapCut, Premiere বা একই ধরনের এডিটরে এক্সপোর্টের পর সাবটাইটেল বার্ন-ইন করুন। সাবটাইটেল আগে থেকে চাইলে টকিং-হেড মোডে স্যুইচ করুন — এই মোডের ভিডিওতে ন্যারেশনের সঙ্গে সিঙ্ক করা সাবটাইটেল থাকে।

## ডেমোতে চেষ্টা করে দেখুন

অনলাইন Demo ও Studio দুটোতেই টকিং-হেড মোডের প্রবেশপথ আছে, আর /api-docs-এ সম্পূর্ণ API খোলা। এখনই একটি ইমেজ থেকে ন্যারেটেড প্রেজেন্টার ভিডিও তৈরি করুন।

- [ডেমো ব্যবহার করুন](https://video.lichuanyang.top/bn/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/bn/guides/narration-subtitles
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top