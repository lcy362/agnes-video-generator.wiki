> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fa)

> ⚠️ **यह पृष्ठ स्थानांतरित हो गया है। आधिकारिक वेबसाइट अब यह सामग्री यहाँ उपलब्ध कराती है:** [Agnes मॉडल API गाइड](https://video.lichuanyang.top/hi/api-docs)。对应 wiki 页面：[[API-Docs.hi]]。
> 🔗 **New official page:** https://video.lichuanyang.top/hi/api-docs

# Agnes मॉडल API गाइड

सीधे HTTP से Agnes वीडियो मॉडल कॉल करें — बिना थर्ड-पार्टी टूल, पूरे Python उदाहरण शामिल

## पूर्वापेक्षाएँ

API कॉल करने से पहले आपको चाहिए:

- एक मान्य Agnes API की (Agnes क्लाउड प्लेटफ़ॉर्म से प्राप्त करें)
- बुनियादी HTTP अनुरोध ज्ञान (Python उदाहरण दिए गए हैं, कोई भी भाषा काम करती है)

## API एंडपॉइंट

प्रमाणीकरण — सभी API अनुरोधों में हेडर में Bearer टोकन प्रमाणीकरण आवश्यक है:

## रिक्वेस्ट बॉडी

निम्नलिखित JSON पैरामीटर के साथ POST अनुरोध भेजें:

| पैरामीटर | प्रकार | आवश्यक | विवरण |
| --- | --- | --- | --- |
| string | string | हाँ | वीडियो विवरण टेक्स्ट (अंग्रेज़ी या चीनी), अनुशंसित 20-200 कैरेक्टर |
| number | string | नहीं | वीडियो अवधि सेकंड में, डिफ़ॉल्ट 5, रेंज 3-30 |
| string | string | नहीं | रेज़ोल्यूशन: 720p / 1080p, डिफ़ॉल्ट 1080p |
| string | string | नहीं | वीडियो स्टाइल: cinematic / anime / realistic / abstract |
| boolean | string | नहीं | AI नैरेशन जनरेट करें, डिफ़ॉल्ट false |
| string | string | नहीं | नैरेशन भाषा: zh / en / ja / ko आदि, narration=true होना चाहिए |
| boolean | string | नहीं | सबटाइटल जनरेट करें, डिफ़ॉल्ट false |

## संपूर्ण Python उदाहरण

एक संपूर्ण Python उदाहरण — टास्क सबमिट करें, स्थिति पोल करें, वीडियो पाएँ:

कोड नहीं लिखना चाहते? — ऊपर दिए गए सभी API कॉल — प्रमाणीकरण, पैरामीटर असेंबली, स्थिति पोलिंग, त्रुटि पुनर्प्रयास — Agnes Video Generator पहले से ही आपके लिए संभालता है। बस अपना ब्राउज़र खोलें, अपना आइडिया टाइप करें, और एक क्लिक में वीडियो जनरेट करें। Agnes वीडियो मॉडल इस्तेमाल करने का यह सबसे आसान तरीका है।

## Official Resources

- Official page: https://video.lichuanyang.top/hi/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top