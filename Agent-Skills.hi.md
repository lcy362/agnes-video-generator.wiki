> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# AI एजेंट से यह प्रोजेक्ट चलाएँ

एक स्किल इंस्टॉल करें, फिर बस वांछित परिणाम बताएँ

यह स्किल स्वतंत्र है — यह स्वयं सेवा इंस्टॉल करती है, वीडियो बनाती है और विफलता का कारण ढूँढती है; यह प्रोजेक्ट केवल वह इंजन है जिसे वह चलाती है। आपको यह रिपॉज़िटरी clone करने या कोई कमांड याद रखने की ज़रूरत नहीं।

> 📖 **Official page:** [AI एजेंट से यह प्रोजेक्ट चलाएँ](https://video.lichuanyang.top/hi/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/hi/guides/agent-skills

## यह क्या करती है: एक चक्र

- इंस्टॉल: वातावरण जाँचें, सहमति लें, सेवा को `~/.agnes-video` में रखें, शुरू करें और सत्यापित करें
- बनाएँ: पाइपलाइन चुनें, API कुंजी सुरक्षित रूप से लें, कार्य भेजें और प्रगति बताएँ
- सौंपें: फ़ाइल को आउटपुट निर्देशिका में कॉपी करें और पथ, अवधि व रिज़ॉल्यूशन बताएँ
- निदान: विफलता पर साक्ष्य जुटाएँ और वर्गीकृत करें — कॉन्फ़िग, अपस्ट्रीम क्षमता, या वास्तविक दोष
- सुधार: आपकी सहमति के बाद छोटा दोष ठीक करें, प्री-फ़्लाइट चलाएँ और PR खोलें

## इंस्टॉल: दो कमांड

**अनुशंसित: flint से इंस्टॉल करें**

flint एक लोकल-फ़र्स्ट, ओपन-सोर्स स्किल मैनेजर है: इस स्किल को एक बार पंजीकृत करें और किसी भी एजेंट या प्रोजेक्ट निर्देशिका में वितरित करें। यह केवल स्थानीय स्रोत पढ़ता है और आपके लिए clone नहीं करता, इसलिए पंजीकृत करने वाला स्रोत ऊपर clone की गई निर्देशिका है। मुफ़्त और ओपन सोर्स; स्टार का स्वागत है।

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**एजेंट खुद सेवा इंस्टॉल करता है**

स्किल ज़रूरत पर सेवा इंस्टॉल और शुरू करती है, इसलिए पहले कुछ clone करने की ज़रूरत नहीं। रनटाइम, कॉन्फ़िग और तैयार वीडियो एक ही डेटा रूट में रहते हैं, और अगली बार कुछ भी इंस्टॉल नहीं होता।

**या: हाथ से कॉपी करें (flint के बिना)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

वही स्किल एक सामान्य निर्देशिका है: इसे प्रोजेक्ट के .agents/skills/ में कॉपी करें (जो भी एजेंट उस निर्देशिका को पढ़ता है, उपयोग कर सकता है)। कीमत: हर प्रोजेक्ट और हर नए एजेंट के लिए दोहराना।

## इंस्टॉल के बाद परिणाम माँगें

- मेरा कार्य विफल हुआ — कारण खोजो और बताओ कि सुधारना उचित है या नहीं।
- क्रिएटिव वीडियो बिना आवाज़ के आया। मुझे वाचन और उपशीर्षक चाहिए — सेट करो और चलाओ।
- मेरा पूरा हुआ कार्य लो, स्टोरीबोर्ड प्रॉम्प्ट सुधारो, फिर केवल प्रभावित हिस्सा दोबारा बनाओ।

- [कौशल रिपॉज़िटरी](https://github.com/lcy362/agnes-video-generator-skills)
- [पूरी गाइड (रिपॉज़िटरी दस्तावेज़)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## जहाँ एजेंट सबसे उपयोगी है: मैनुअल मोड

मैनुअल मोड पाइपलाइन को चेकपॉइंट पर रोकता है: एजेंट आर्टिफ़ैक्ट मैनिफ़ेस्ट पढ़ता है, फ़ाइल को वहीं संपादित करता है, दिखाता है कि कौन-से आगे के चरण दोबारा चलेंगे, और पुष्टि करता है। "वाचन निखारो" एक ही अनुरोध बन जाता है।

- [मैनुअल मोड गाइड](https://video.lichuanyang.top/hi/guides/manual-mode)

## अभी शुरू करें

एजेंट ज़रूरी नहीं: वेब Studio में इंस्टॉल नहीं चाहिए, और स्व-होस्टेड संस्करण सबसे सक्षम है।

- [स्व-होस्टिंग गाइड](https://video.lichuanyang.top/hi/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/hi/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/hi/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top