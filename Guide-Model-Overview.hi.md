> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.fa)

> ⚠️ **यह पृष्ठ स्थानांतरित हो गया है। आधिकारिक वेबसाइट अब यह सामग्री यहाँ उपलब्ध कराती है:** [Agnes AI वीडियो मॉडल परिचय](https://video.lichuanyang.top/hi/api-docs)。对应 wiki 页面：[[API-Docs.hi]]。
> 🔗 **New official page:** https://video.lichuanyang.top/hi/api-docs

# Agnes AI वीडियो मॉडल परिचय

Agnes वीडियो मॉडल की क्षमताएँ एक बार में देखें: कोर फ़ंक्शन से वर्ज़न एवोल्यूशन तक, यह एक लेख काफ़ी है।

## Agnes क्या है?

Agnes मुफ़्त और ओपन AI वीडियो जनरेशन मॉडल की एक सीरीज़ है, जो text-to-video (Text-to-Video) और image-to-video (Image-to-Video) जैसे कई मोड सपोर्ट करती है। मॉडल क्लाउड में इनफ़रेंस करते हैं, उपयोगकर्ता बिना हाई-एंड GPU भी प्रोफेशनल AI वीडियो पा सकते हैं। Agnes ओपन सोर्स कम्युनिटी द्वारा संचालित है और लगातार इटरेट होता है — v1 के बेसिक टेक्स्ट-टू-वीडियो से लेकर v3 के जटिल सीन नैरेशन और मल्टीलिंगुअल आवाज़ तक, क्षमता की सीमा लगातार बढ़ रही है।

## मुख्य क्षमताएँ

- **टेक्स्ट-टू-वीडियो** — टेक्स्ट विवरण दर्ज करें और मॉडल संबंधित वीडियो सीन जनरेट करता है। चीनी और अंग्रेज़ी प्रॉम्प्ट, समायोज्य अवधि (3-30s), रेज़ोल्यूशन (720p-1080p) और स्टाइल (सिनेमैटिक/एनीमे/रियलिस्टिक) सपोर्ट करता है।
- **इमेज-टू-वीडियो** — शुरुआती फ्रेम के रूप में एक इमेज अपलोड करें और मॉडल इमेज की सामग्री व स्टाइल के आधार पर वीडियो जनरेट करता है। प्रोडक्ट डेमो, लोगो एनीमेशन और सटीक फर्स्ट-फ्रेम नियंत्रण चाहने वाले सीनों के लिए आदर्श।
- **AI TTS नैरेशन** — अपने वीडियो के लिए अपने आप बहुभाषी वॉइसओवर नैरेशन जनरेट करें। चीनी, अंग्रेज़ी, जापानी, कोरियाई और अन्य सहित 22+ भाषाएँ सपोर्ट करता है। बिना किसी अतिरिक्त लागत के स्वाभाविक आवाज़ें।
- **ऑटो सबटाइटल** — नैरेशन भाषा के आधार पर अपने आप समय-संरेखित सबटाइटल जनरेट करें। कस्टमाइज़ेबल सबटाइटल स्टाइल और स्थिति, SRT एक्सपोर्ट सपोर्ट के साथ।

## मॉडल वर्शन

| वर्शन | रिलीज़ तिथि | मुख्य सुधार | स्थिति |
| --- | --- | --- | --- |
| Agnes v1 | 2024 Q1 | बुनियादी टेक्स्ट-टू-वीडियो, 3-10s, फिक्स्ड स्टाइल | संग्रहित |
| Agnes v2 | 2024 Q3 | इमेज-टू-वीडियो, मल्टी-स्टाइल सपोर्ट, चुनने योग्य रेज़ोल्यूशन जोड़ा गया | उपलब्ध |
| Agnes v3 | 2025 Q1 | जटिल सीन नैरेशन, बहुभाषी TTS, ऑटो सबटाइटल, 30s तक विस्तारित | अनुशंसित |

## एक्सेस कैसे करें

Agnes मॉडल को कॉल करने के तीन तरीके हैं:

- सीधे REST API — सबसे लचीला, अपने एप्लिकेशन में इंटीग्रेट करने वाले डेवलपर्स के लिए आदर्श
- Agnes Video Generator ओपन-सोर्स टूल — बिना कोड के GUI, एक क्लिक जनरेशन
- Agnes क्लाउड प्लेटफ़ॉर्म — ऑनलाइन वेब इंटरफ़ेस, साइन अप करके इस्तेमाल शुरू करें

## Official Resources

- Official page: https://video.lichuanyang.top/hi/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top