> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# मुफ़्त Agnes AI API की पाएँ — संपूर्ण गाइड

Agnes Video Generator की हर AI क्षमता मुफ़्त Agnes API पर चलती है। 3 मिनट में रजिस्टर करें, तीन तरीकों से कॉन्फ़िगर करें, ज़ीरो कॉस्ट पर AI वीडियो बनाना शुरू करें।

> 📖 **Official page:** [मुफ़्त Agnes AI API की पाएँ — संपूर्ण गाइड](https://video.lichuanyang.top/hi/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/hi/guides/api-key

## की कैसे पाएँ

1. **साइन-अप पेज खोलें**

platform.agnes-ai.com पर जाएँ और अपने ईमेल से रजिस्टर करें — पूरी तरह मुफ़्त, क्रेडिट कार्ड की ज़रूरत नहीं।
2. **की मैनेजमेंट खोलें**

लॉग इन करने के बाद कंसोल में "API की" या "की मैनेजमेंट" खोजें।
3. **अपनी की बनाएँ और कॉपी करें**

क्रिएट पर क्लिक करें, फिर अपनी API की कॉपी करें — अक्षरों और संख्याओं की एक लंबी स्ट्रिंग। इसे किसी सुरक्षित जगह रखें।
4. **मुफ़्त में इस्तेमाल शुरू करें**

की को Web UI में पेस्ट करें या एनवायरनमेंट वेरिएबल के रूप में सेट करें, और बिना किसी सीमा के मुफ़्त में वीडियो जनरेट करना शुरू करें।（प्रति मिनट अधिकतम 16 API अनुरोध）

## तीन कॉन्फ़िगरेशन तरीके

कोई भी एक चुनें — शुरुआती लोग तरीका 1 से शुरू करें।

### तरीका 1: Web UI में पेस्ट करें (शुरुआती के लिए अनुशंसित)

सर्विस शुरू होने के बाद http://localhost:8765 खोलें, की को पेज के ऊपर वाले इनपुट बॉक्स में पेस्ट करें और सेव करें — यह तुरंत प्रभावी होती है।


### तरीका 2: AGNES_API_KEY एनवायरनमेंट वेरिएबल

Docker और सर्वर डिप्लॉयमेंट के लिए सबसे अच्छा — की कभी UI में नहीं आती।

```bash
export AGNES_API_KEY="your-api-key"
# या स्टार्ट कमांड से पहले लगाएँ:
AGNES_API_KEY=your-api-key ./start.sh
```

### तरीका 3: API के ज़रिए सेट करें

Web UI में भरने के बराबर — स्क्रिप्टेड कॉन्फ़िगरेशन के लिए अच्छा।

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## की काम करती है यह कैसे जाँचें

- सेव करके जनरेट करना शुरू करें — अगर की गलत है, तो जनरेशन 401 त्रुटि देता है।
- की के आसपास अतिरिक्त स्पेस कॉपी न करें; एक अकेला स्पेस प्रमाणीकरण तोड़ देता है।

## की का उपयोग कहाँ कर सकते हैं

- आधिकारिक वेबसाइट का ऑनलाइन demo (बिना इंस्टॉल — की पेस्ट करें और शुरू)
- लोकल डिप्लॉय किया गया Agnes Video Generator (सेल्फ-होस्टिंग गाइड देखें)
- वेब-आधारित Studio (अपने ब्राउज़र में सीन जोड़ें)
- सीधे Agnes API कॉल (API दस्तावेज़ और कॉल गाइड देखें)

## 3 मिनट में हो जाता है — अभी बनाना शुरू करें

की मिलते ही आज़माने का सबसे तेज़ तरीका आधिकारिक ऑनलाइन demo है — इंस्टॉल करने के लिए कोई सॉफ़्टवेयर नहीं।

[ऑनलाइन demo खोलें →](https://video.lichuanyang.top/hi/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/hi/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top