> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fa)

# सेल्फ-होस्टिंग गाइड — AI वीडियो जनरेटर 4 तरीकों से मुफ़्त चलाएँ

Agnes Video Generator को अपने कंप्यूटर या सर्वर पर चलाएँ: मैनुअल, Docker, npm या AI एजेंट — कोई भी चुनें, पूरी तरह मुफ़्त, GPU की ज़रूरत नहीं।

> 📖 **Official page:** [सेल्फ-होस्टिंग गाइड — AI वीडियो जनरेटर 4 तरीकों से मुफ़्त चलाएँ](https://video.lichuanyang.top/hi/guides/self-hosting)
> 🔗 **原文链接：** https://video.lichuanyang.top/hi/guides/self-hosting

## पर्यावरण आवश्यकताएँ

डिप्लॉय करने से पहले सुनिश्चित करें कि आपकी मशीन इन आवश्यकताओं को पूरा करती है (Docker चुनने पर इसे छोड़ें — इमेज में सब कुछ बंडल है):

- Python 3.10+ (मैनुअल और npm तरीकों के लिए आवश्यक)
- ffmpeg (सिर्फ मैनुअल तरीके के लिए; Docker और npm इसे बंडल करते हैं)
- Node.js 18+ (सिर्फ npm तरीके के लिए)
- Git (रेपोज़िटरी क्लोन करने के लिए)
- न GPU, न बड़ी RAM — सारी AI गणना क्लाउड में होती है, एक साधारण लैपटॉप काफी है

## चार डिप्लॉयमेंट तरीके

कोई भी एक चुनें और सर्विस शुरू हो जाती है; ब्राउज़र में http://localhost:8765 खोलें।

### तरीका A: मैनुअल डिप्लॉयमेंट (start.sh)

सबसे पारंपरिक तरीका — उन लोगों के लिए बढ़िया जो हर कदम देखना चाहते हैं।

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
./start.sh
```

स्क्रिप्ट अपने आप वर्चुअल एनवायरनमेंट बनाती है, डिपेंडेंसी इंस्टॉल करती है और ब्राउज़र खोलती है। मैनुअल शुरुआत: python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python server.py

### तरीका B: Docker डिप्लॉयमेंट

न Python, न ffmpeg इंस्टॉलेशन — एक कमांड से शुरू; इमेज linux/amd64 और linux/arm64 के लिए GHCR और Docker Hub दोनों पर पब्लिश होती हैं।

```bash
docker run -d -p 8765:8765 \
  -e AGNES_API_KEY=<आपकी-api-की> \
  -v ~/agnes-data/working:/app/.working_dir \
  -v ~/agnes-data/config:/app/.agnes_config \
  ghcr.io/lcy362/free-short-video:latest
```

Docker Hub उपयोगकर्ता: इमेज का नाम lcy362/free-short-video:latest से बदलें। दोनों डेटा डायरेक्टरी को हमेशा माउंट करें, नहीं तो कंटेनर दोबारा बनने पर आपके वीडियो और सेटिंग्स खो जाती हैं। PowerShell में \ लाइन कंटिन्यूएशन की जगह बैकटिक ` इस्तेमाल करें।

### तरीका C: npm डिप्लॉयमेंट (CLI)

एक कमांड पूरी सर्विस शुरू करता है — न क्लोनिंग, न मैनुअल एनवायरनमेंट सेटअप, ffmpeg अपने आप बंडल होता है।

```bash
npx free-short-video
# या ग्लोबल इंस्टॉल करके चलाएँ: free-short-video (छोटा उपनाम: fsv)
AGNES_API_KEY=<आपकी-api-की> npx free-short-video
```

विकल्प: पोर्ट बदलने के लिए --port <n>, LAN एक्सेस के लिए --host 0.0.0.0, ब्राउज़र अपने आप न खोलने के लिए --no-open। पहली बार चलाने पर वर्चुअल एनवायरनमेंट बनता है और डिपेंडेंसी अपने आप इंस्टॉल होती हैं।

### तरीका D: AI एजेंट सहायता से डिप्लॉयमेंट

प्रोजेक्ट AI कोडिंग असिस्टेंट के लिए बना है — किसी एजेंट से डिप्लॉयमेंट करवाएँ।

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
# फिर अपने AI एजेंट से कहें:
"इस प्रोजेक्ट का AGENTS.md पढ़ें, डिपेंडेंसी इंस्टॉल करें, API की कॉन्फ़िगर करें और सर्विस शुरू करें।"
```

प्रोजेक्ट में AGENTS.md डिप्लॉयमेंट गाइड शामिल है जिसमें चार-स्तरीय सत्यापन चेकलिस्ट है जिसे एजेंट चलाकर रिपोर्ट करता है।

## डिप्लॉयमेंट कैसे सत्यापित करें

- ब्राउज़र खुलता है (या आप http://localhost:8765 पर जाते हैं) — Agnes Video Generator UI दिखना सफलता है
- पेज के ऊपर अपनी मुफ़्त API की पेस्ट करें और जनरेट करना शुरू करें
- समय संदर्भ: सिंपल वीडियो ≈ 1–3 मिनट, क्रिएटिव लंबा वीडियो (5 सीन) ≈ 10–20 मिनट

## उपयोग टिप्स

- रिज़्यूम: रुकावट के बाद सर्विस दोबारा शुरू करें और टास्क सूची में अधूरे टास्क पर 'रिज़्यूम' पर क्लिक करें
- आउटपुट डायरेक्टरी: सभी आर्टिफैक्ट .working_dir/{timestamp}_{task_id}/ में रहते हैं; final_video.mp4 फाइनल वीडियो है (नैरेशन और सबटाइटल के साथ)
- पोर्ट व्यस्त: अगर पोर्ट 8765 लिया हुआ है, तो macOS/Linux पर lsof -ti:8765 | xargs kill चलाएँ; Windows पर netstat -ano | findstr :8765 से PID निकालें, फिर taskkill
- प्रति मिनट 16 API कॉल की रेट सीमा है — यह सेवा को मुफ़्त रखती है; यह आपके कंप्यूटर का धीमा होना नहीं है

## इंस्टॉल नहीं करना चाहते?

आधिकारिक वेबसाइट खोलें और मुफ़्त में ऑनलाइन आज़माएँ — किसी इंस्टॉलेशन की ज़रूरत नहीं।

[ऑनलाइन आज़माएँ →](https://video.lichuanyang.top)

## Official Resources

- Official page: https://video.lichuanyang.top/hi/guides/self-hosting
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top