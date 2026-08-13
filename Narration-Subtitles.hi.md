> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fa)

# वॉयसओवर और सबटाइटल: AI वीडियो में आवाज़ जोड़ना

टॉकिंग-हेड मोड में बिल्ट-इन TTS आवाज़ और लिप सिंक होता है; सामान्य टेक्स्ट-टू-वीडियो में नैरेशन और सबटाइटल आपको खुद जोड़ने पड़ते हैं।

शुरुआत में आम सवाल उठता है: क्या AI से बने वीडियो में अपने-आप नैरेशन आता है? क्या मुझे खुद सबटाइटल जोड़ने होंगे? इसका जवाब इस बात पर निर्भर करता है कि आप कौन-सा जनरेशन मोड इस्तेमाल करते हैं। टॉकिंग-हेड मोड में आवाज़ और लिप सिंक मॉडल के अंदर ही अपने-आप बन जाते हैं। जबकि सामान्य टेक्स्ट-टू-वीडियो में सिर्फ़ विज़ुअल मिलते हैं — न नैरेशन, न सबटाइटल। यह गाइड दोनों मामलों और सबटाइटल जोड़ने का तरीका समझाती है।

> 📖 **Official page:** [वॉयसओवर और सबटाइटल: AI वीडियो में आवाज़ जोड़ना](https://video.lichuanyang.top/hi/guides/narration-subtitles)
> 🔗 **原文链接：** https://video.lichuanyang.top/hi/guides/narration-subtitles

## टॉकिंग-हेड मोड: एक रेफ़रेंस इमेज काफ़ी है नैरेटेड प्रेज़ेंटर वीडियो के लिए

टॉकिंग-हेड मोड में सिर्फ़ एक डिजिटल ह्यूमन रेफ़रेंस इमेज चाहिए, जिससे एक व्यक्ति बोलते हुए का वीडियो बन जाता है। नैरेशन बिल्ट-इन TTS से अपने-आप बनता है और लिप सिंक मॉडल के अंदर ही होता है — न अतिरिक्त आवाज़ रिकॉर्डिंग, न मैनुअल अलाइनमेंट। ध्यान दें: मल्टी-कैरेक्टर सीन और उन्नत मोशन लाइब्रेरी HeyGen, Synthesia या D-ID जैसे बाहरी प्लेटफ़ॉर्म पर उपलब्ध हैं, और यहाँ के टॉकिंग-हेड मोड का हिस्सा नहीं हैं।

> 💡 टिप: एक प्रेज़ेंटर इमेज और बिल्ट-इन TTS ही काफ़ी है — किसी अतिरिक्त आवाज़ टूल की ज़रूरत नहीं।

## सामान्य टेक्स्ट-टू-वीडियो: डिफ़ॉल्ट रूप से नैरेशन नहीं

अगर आप सिर्फ़ टेक्स्ट प्रॉम्प्ट को वीडियो में बदलते हैं और फ्रेम में कोई बोल नहीं रहा है, तो नतीजे में न अपने-आप आवाज़ होगी, न सबटाइटल। आपको सिर्फ़ साफ़ विज़ुअल मिलते हैं, और नैरेशन व सबटाइटल खुद अपने एडिटिंग टूल में संभालने होते हैं। जनरेशन सीमाएँ भी नोट करें: हर क्लिप अधिकतम 15–20 सेकंड, रिज़ॉल्यूशन 720p, और रेट लिमिट 16 रिक्वेस्ट प्रति मिनट।

## सबटाइटल कैसे जोड़ें?

सामान्य टेक्स्ट-टू-वीडियो क्लिप में कैप्शन नहीं होते: CapCut, Premiere या इसी तरह के एडिटर से एक्सपोर्ट के बाद सबटाइटल बर्न-इन करें। अगर सबटाइटल पहले से चाहिए, तो टॉकिंग-हेड मोड पर स्विच करें — इस मोड के वीडियो में नैरेशन के साथ सिंक किए गए सबटाइटल आते हैं।

## डेमो में आज़माएँ

ऑनलाइन Demo और Studio दोनों में टॉकिंग-हेड का प्रवेश द्वार है, और /api-docs में पूरा API उपलब्ध है। अभी एक इमेज से नैरेटेड प्रेज़ेंटर वीडियो बनाएँ।

- [डेमो आज़माएँ](https://video.lichuanyang.top/hi/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/hi/guides/narration-subtitles
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top