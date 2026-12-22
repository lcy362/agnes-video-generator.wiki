> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fa)

# पाँच मोड के लिए Prompt लिखने का तरीका

टेक्स्ट-टू-वीडियो, क्रिएटिव लंबा वीडियो, मैनुस्क्रिप्ट वीडियो, कविता वीडियो और डिजिटल प्रेजेंटर — हर मोड की पृथक विधि

prompt लिखने से पहले सोच लें कि कौन सा मोड इस्तेमाल करना है: text-to-video (एक क्लिप का विवरण, सब्जेक्ट लॉक करने के लिए रेफ़रेंस इमेज भी लगा सकते हैं), क्रिएटिव लॉन्ग वीडियो (कहानी लाइन + सीन लिस्ट), मैनुस्क्रिप्ट वीडियो (पूरा मैनुस्क्रिप्ट ऑटो-स्प्लिट), कविता वीडियो (मूल कविता की हर पंक्ति अलग करके इमेज बनाना) या डिजिटल प्रेज़ेंटर (रेफ़रेंस इमेज + वॉइस-ओवर स्क्रिप्ट, आवाज़ और सबटाइटल अपने आप, देखें 「आवाज़ और सबटाइटल」)। पाँचों मोड की लिखाई का फ़ोकस अलग है, नीचे एक-एक करके समझाते हैं। सभी मोड पर एक ही सीमाएँ लागू होती हैं: लगभग 16 रिक्वेस्ट/मिनट, अधिकतम 720p, एक सीन अधिकतम 4–12 सेकंड।

> 📖 **Official page:** [पाँच मोड के लिए Prompt लिखने का तरीका](https://video.lichuanyang.top/hi/guides/prompt-tips)
> 🔗 **原文链接：** https://video.lichuanyang.top/hi/guides/prompt-tips

## पाँच मोड, पाँच तरीके

हर मोड में प्रॉम्प्ट की दिशा अलग होती है।

| Mode | What to write | Try an example |
| --- | --- | --- |
| टेक्स्ट-टू-वीडियो (एक खंड) | एक पैराग्राफ में दृश्य का सीधा वर्णन: विषय, क्रिया, पृष्ठभूमि, आलोक। वायस-ओवर की पंक्ति जैसा लिखें — ऐसे शब्द जिन्हें चित्रित किया जा सके। विषय को स्थिर रखने के लिए एक संदर्भ इमेज लगा सकते हैं (इमेज-टू-वीडियो)। | उदाहरण: सरल टेक्स्ट वीडियो |
| क्रिएटिव लंबा वीडियो (मल्टी-शॉट) | एक पंक्ति की कहानी + प्रत्येक दृश्य की सूची: समय, स्थान, पात्र, क्रिया, माहौल। मॉडल हर दृश्य बनाकर जोड़ता है। | उदाहरण: क्रिएटिव लंबा वीडियो |
| मैनुस्क्रिप्ट वीडियो (लंबा) | पूरा लेख या स्क्रिप्ट सीधे दें: AI पढ़ने के समय के अनुसार खंड करता है, हर भाग के लिए दृश्य बनाता है, फिर एक समान वॉयसओवर और सबटाइटल जोड़कर जोड़ देता है। समझाने वाले और कोर्स कंटेंट के लिए उपयुक्त। | उदाहरण: मैनुस्क्रिप्ट वीडियो |
| कविता वीडियो | एक कविता दें, AI पंक्ति दर पंक्ति विभाजित करता है: मूल पंक्ति पढ़ी जाती है और सबटाइटल होती है, हर पंक्ति के अर्थ के अनुसार चित्र बनते हैं और एक वातावरणीय लघु फिल्म में जुड़ते हैं। क्लासिक कविता और मूड एनीमेशन के लिए आदर्श। | उदाहरण: कविता वीडियो |
| डिजिटल प्रेजेंटर | संदर्भ इमेज + पढ़ी जाने वाली स्क्रिप्ट। चेहरा इमेज से, स्वर स्क्रिप्ट से तय होता है; वॉयसओवर और सबटाइटल स्वतः। शिक्षा और समाचार के लिए उपयुक्त। | उदाहरण: प्रेजेंटर |

## सामान्य लेखन बिंदु

**विस्तार से लिखें**

अमूर्त विशेषण को खींची जा सकने वाली इमेज में बदलें। «सुंदर नर्तकी» नहीं, बल्कि «बारिश में गीले प्लेटफ़ॉर्म पर लाल कपड़े में घूमती हुई लड़की»।

**एक वाक्य एक दृश्य**

पूर्ण विराम और अर्धविराम से दृश्य तथा गति को बाँटें; एक वाक्य में एक क्रिया। तीन घटनाओं को एक वाक्य में न ऐँ।

**प्रकाश व कोण लिखें**

प्रकाश स्रोत, कंट्रास्ट, गहराई व कोण लिखिए (गर्म सीमा प्रकाश, उथली गहराई, हाथ में कमरा-का-ऐंगल)। सही प्रकाश से गुणवत्ता तुरंत ऊपर जाती है।

**पहली पंक्ति में शैली चुनें**

शुरुआत में पूरे वीडियो की शैली तय करें: साइबरपंक नियॉन, वॉटरकलर, अर्तु। शैली निश्चित होने से आगे के दृश्य भी संगत रहते हैं।

## आम गलतियाँ

- **एक ही प्रॉम्प्ट में कई दृश्य** — «विस्फोट + पीछा + प्रेम» एक वाक्य में — मॉडल बेतरतीब से कुछ चुन लेता है और दृश्य बिगड़ जाता है। एक बार में एक ही दृश्य लिखें।
- **सिर्फ विशेषण** — «सुंदर, शानदार» समीक्षा है, आदेश नहीं। उन्हें प्रकाश, संरचना, क्रिया और फ्रेम में बदलें।
- **विषय की एकरूपता भूलना** — हर दृश्य में चेहरा बदलना विषय के स्थिर न होने का संकेत है। संदर्भ इमेज दें या विशेषताओं को दोहराएँ।

## Demo में आज़माएँ

इन नियमों के अनुसार एक पंक्ति लिखें और Demo में डालें — तुरंत बन जाएगा। मुफ़्त।

- [वेब संस्करण](https://video.lichuanyang.top/hi/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/hi/guides/prompt-tips
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top