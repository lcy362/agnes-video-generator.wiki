> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fa)

# मुफ़्त टोकन: टेक्स्ट मॉडल API मुफ़्त में पाने के दो तरीके

AMD Radeon Cloud और OpenRouter के मुफ़्त मॉडल को Agnes Video Generator के टेक्स्ट प्रोवाइडर से जोड़ें और AI स्क्रीनराइटिंग व प्रॉम्प्ट बिना खर्च चलाएँ

v7.0.0 से Agnes Video Generator की टेक्स्ट जनरेशन लेयर बाहरी प्रोवाइडर स्वीकार करती है। AI स्क्रीनराइटिंग, सीन प्रॉम्प्ट, कविता विभाजन, पांडुलिपि सेगमेंटेशन और इमेज प्रॉम्प्ट रीराइटिंग अब ज़रूरी नहीं कि बिल्ट-इन Agnes मॉडल पर चलें — ये आपके खुद सेट किए मुफ़्त मॉडल पर चल सकते हैं। अभी दो विकल्प काम के हैं: AMD का आधिकारिक Radeon Cloud मुफ़्त मॉडल API, और OpenRouter के वे मुफ़्त मॉडल जिनका ID `:free` पर खत्म होता है।

> 📖 **Official page:** [मुफ़्त टोकन: टेक्स्ट मॉडल API मुफ़्त में पाने के दो तरीके](https://video.lichuanyang.top/hi/guides/free-tokens)
> 🔗 **原文链接：** https://video.lichuanyang.top/hi/guides/free-tokens

## दो मुफ़्त विकल्प

### AMD Radeon Cloud — AMD का आधिकारिक मुफ़्त मॉडल API

टेक्स्ट मॉडल के लिए हम अभी AMD Radeon Cloud की सलाह देते हैं — AMD का आधिकारिक मुफ़्त मॉडल API। अन्य विक्रेताओं के मुफ़्त मॉडल भी समर्थित हैं (पेड मॉडल भी चलते हैं, पर उनकी ज़रूरत नहीं)।

- key कैसे लें: Token Factory में लॉग इन करें और Public Free Model APIs खोलें (फ़ोन, ईमेल या GitHub लॉगिन काफ़ी है — कार्ड की ज़रूरत नहीं)।
- प्रोटोकॉल में ‘OpenAI-संगत’ चुनें और नीचे दिया Base URL इस्तेमाल करें।
- मुफ़्त साझा एंडपॉइंट पर कई प्रमुख मॉडल (जैसे DeepSeek-V4-Flash, Qwen3.8-Flash-Next, MiniCPM5-1B) उपलब्ध हैं; एक ही key सबके लिए काम करती है — असली सूची पेज पर देखें।
- ध्यान दें: साझा एंडपॉइंट key और IP के हिसाब से सीमित है और उसकी दैनिक सीमा है; यह डिबगिंग और हल्के टेक्स्ट कामों के लिए ठीक है, प्रोडक्शन-स्तर के उच्च-समवर्ती API के लिए नहीं।

**Base URL (OpenAI-संगत प्रोटोकॉल)**: `https://developer.amd.com.cn/radeon/api/v1`

- [Token Factory से key लें](https://developer.amd.com.cn/radeon/modelapis)

### OpenRouter — मुफ़्त मॉडल एग्रीगेशन गेटवे

OpenRouter कई विक्रेताओं के मॉडल को एक OpenAI-संगत एंडपॉइंट के पीछे जोड़ देता है, और इनमें से कई के मुफ़्त वेरिएंट हैं: अगर मॉडल ID `:free` पर खत्म हो तो उसे मुफ़्त में कॉल कर सकते हैं, और एक key सभी मॉडल के लिए चलती है। जब एक साथ कई मॉडल चाहिए या लेखन शैली की तुलना करनी हो तो यह सुविधाजनक है।

- key कैसे लें: OpenRouter पर रजिस्टर करें (Google या GitHub लॉगिन काफ़ी है), फिर Keys पेज पर API key बनाएँ — कार्ड की ज़रूरत नहीं।
- मुफ़्त मॉडल के उदाहरण: `z-ai/glm-5.2:free`, `qwen/qwen3.8-27b:free`, `google/gemma-4-31b-it:free`, `nvidia/nemotron-3-super-120b-a12b:free` आदि; सूची बदलती रहती है, आधिकारिक मुफ़्त मॉडल सूची देखें।
- सीमाएँ: मुफ़्त वेरिएंट पर प्रति मिनट और प्रति दिन अनुरोध की सीमा है, जो खाते द्वारा अब तक खरीदे गए क्रेडिट के हिसाब से तय होती है, और अतिरिक्त खाते या key इसे बायपास नहीं कर सकते; अपस्ट्रीम प्रोवाइडर 429 भी लौटा सकता है, ऐसे में दोबारा कोशिश ही काफ़ी है।
- इस्तेमाल: प्रोटोकॉल फिर ‘OpenAI-संगत’ है, Base URL नीचे है, और प्रोवाइडर की मॉडल सूची में मॉडल id (`:free` प्रत्यय सहित) डाल दें।

**Base URL (OpenAI-संगत प्रोटोकॉल)**: `https://openrouter.ai/api/v1`

- [OpenRouter पर key बनाएँ](https://openrouter.ai/keys)

## सेल्फ-होस्टेड वर्शन में जोड़ने के चरण

1. 1. AMD या OpenRouter से मुफ़्त key लें।
2. 2. सेल्फ-होस्टेड वर्शन 7.0.0 या उससे नया डिप्लॉय करें (वेब Studio अब भी बिल्ट-इन Agnes टेक्स्ट मॉडल इस्तेमाल करता है और बाहरी प्रोवाइडर अभी नहीं खोले गए)।
3. 3. लोकल Web UI (डिफ़ॉल्ट http://localhost:8765) खोलें, सेटिंग्स में ‘प्रोवाइडर प्रबंधन’ पर जाएँ और ‘प्रोवाइडर जोड़ें’ दबाएँ।
4. 4. ‘OpenAI-संगत’ प्रोटोकॉल चुनें, संबंधित Base URL और अपनी key पेस्ट करें, फिर ‘लाएँ’ से मॉडल लें या मॉडल id हाथ से भरें; सेव करके टेक्स्ट मॉडल उस प्रोवाइडर के मॉडल पर बदल दें।

## ध्यान देने योग्य बातें

- यह सुविधा अभी सिर्फ़ सेल्फ-होस्टेड वर्शन (v7.0.0 और नया) में है: वेब Studio अब भी बिल्ट-इन Agnes टेक्स्ट मॉडल इस्तेमाल करता है और आगे के रिलीज़ में इसे जोड़ा जाएगा।
- मुफ़्त कोटा सीमित है और कभी भी बदल सकता है: पहले छोटा काम आज़माएँ, फिर तय करें कि रोज़ इस पर निर्भर रहना है या नहीं।
- key सिर्फ़ आपके सेल्फ-होस्टेड इंस्टेंस (या ब्राउज़र) में रहती है और इस साइट पर अपलोड नहीं होती — फिर भी key सार्वजनिक रूप से साझा न करें।
- इमेज और वीडियो मॉडल के लिए अभी उपयुक्त मुफ़्त विकल्प नहीं मिला, इसलिए वे कॉन्फ़िगर नहीं किए जा सकते; अच्छा मॉडल जानते हों तो GitHub Issue या Discussion खोलें।

## बनाना शुरू करें

मुफ़्त टेक्स्ट मॉडल सेट होने के बाद AI स्क्रीनराइटिंग, सीन प्रॉम्प्ट और इमेज प्रॉम्प्ट आपके ही प्रोवाइडर से जाते हैं, और वीडियो जनरेशन मुफ़्त ही रहता है।

- [वेब Studio खोलें](https://video.lichuanyang.top/hi/studio)
- [सेल्फ-होस्टिंग गाइड](https://video.lichuanyang.top/hi/guides/self-hosting)

## Official Resources

- Official page: https://video.lichuanyang.top/hi/guides/free-tokens
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top