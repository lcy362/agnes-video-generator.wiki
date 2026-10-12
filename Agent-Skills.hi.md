> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# AI एजेंट से यह प्रोजेक्ट चलाएँ

"एजेंट प्रोजेक्ट पढ़े" से "हर एजेंट में एक ही कौशल-सेट" तक — तीन स्तर

इस प्रोजेक्ट में AI कोडिंग सहायकों के लिए लिखा AGENTS.md शामिल है: यह एक दस्तावेज़ पढ़कर एजेंट प्रोजेक्ट इंस्टॉल कर सकता है, वीडियो बना सकता है और विफलता का कारण खोज सकता है। "पहले सीखने" का चरण छोड़ना है तो कौशल-सेट इंस्टॉल करें। कई एजेंट बदल-बदल कर उपयोग करते हैं? तीसरा स्तर है।

> 📖 **Official page:** [AI एजेंट से यह प्रोजेक्ट चलाएँ](https://video.lichuanyang.top/hi/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/hi/guides/agent-skills

## तीन स्तर

### 1. स्तर 1: एजेंट को इस रिपॉज़िटरी की ओर इंगित करें

रिपॉज़िटरी में AGENTS.md है जिसमें पर्यावरण आवश्यकताएँ, चार-स्तरीय परिनियोजन जाँच-सूची और साझा नियम (लॉग प्रीफ़िक्स, रीट्राई मॉडल, i18n नियम) हैं। क्लोन करें और नीचे का वाक्य अपने एजेंट को दें।

> इस प्रोजेक्ट का AGENTS.md पढ़ो, निर्भरताएँ इंस्टॉल करो, API कुंजी सेट करो और सर्वर शुरू करो।

> परिनियोजन सत्यापन जाँच चलाओ।

सीमा: AGENTS.md रिपॉज़िटरी में रहता है, इसलिए एजेंट को उसे पढ़ने की पहुँच चाहिए — और यह कोड बदलने और प्रोजेक्ट चलाने, दोनों को कवर करता है।

### 2. स्तर 2: कौशल-सेट इंस्टॉल करें

कौशल-सेट रोज़मर्रा के कामों को तीन तैयार कौशलों में समेटता है, जिससे एजेंट को प्रोजेक्ट पहले से समझने की ज़रूरत नहीं। इसमें केवल दस्तावेज़ और छोटी स्क्रिप्ट हैं — सेवा कोड नहीं, और कोई कुंजी इनसे नहीं गुज़रती।

**तीन कौशल**

- उपयोग: परिनियोजन, मोड चुनना, कार्य भेजना और निगरानी, मैनुअल मोड चेकपॉइंट पर आर्टिफ़ैक्ट संपादित करना
- समस्या-निवारण: विफलता का असली कारण और यह कि सुधारना उचित है या नहीं
- योगदान: कोड बदलना और PR को CI से पास कराना

**अनुशंसित: flint से इंस्टॉल करें**

flint एक लोकल-फ़र्स्ट, ओपन-सोर्स स्किल मैनेजर है: कौशल एक जगह रखें, एक बार पंजीकृत करें और किसी भी एजेंट या प्रोजेक्ट डायरेक्टरी में पहुँचाएँ। यह केवल स्थानीय स्रोत पढ़ता है और आपके लिए clone नहीं करता — पंजीकृत करने वाला स्रोत ऊपर clone की गई डायरेक्टरी है। मुफ़्त और ओपन सोर्स, Star का स्वागत है।

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory
```

**या: हाथ से कॉपी करें (flint के बिना)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

यही कौशल सामान्य डायरेक्टरी हैं — प्रोजेक्ट की .agents/skills/ में कॉपी करें (वह डायरेक्टरी पढ़ने वाला कोई भी एजेंट)। कीमत: हर प्रोजेक्ट और हर नए एजेंट के लिए दोहराना।

**इंस्टॉल के बाद परिणाम माँगें**

- मेरा कार्य विफल हुआ — कारण खोजो और बताओ कि सुधारना उचित है या नहीं।
- क्रिएटिव वीडियो बिना आवाज़ के आया। मुझे वाचन और उपशीर्षक चाहिए — सेट करो और चलाओ।
- मेरा पूरा हुआ कार्य लो, स्टोरीबोर्ड प्रॉम्प्ट सुधारो, फिर केवल प्रभावित हिस्सा दोबारा बनाओ।

- [कौशल रिपॉज़िटरी](https://github.com/lcy362/agnes-video-generator-skills)
- [पूरी गाइड (रिपॉज़िटरी दस्तावेज़)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### 3. स्तर 3: एक कौशल-सेट, सभी एजेंट

यदि आप कई एजेंट बदल-बदल कर उपयोग करते हैं, तो कौशल रिपॉज़िटरी को flint में एक बार पंजीकृत करें — यह एक स्थानीय-प्राथमिकता कौशल प्रबंधक है: यह symlink या कॉपी द्वारा कौशलों को आपके हर एजेंट और प्रोजेक्ट डायरेक्टरी में पहुँचाता है। सब कुछ स्थानीय चलता है — क्लाउड, खाता या टेलीमेट्री नहीं।

- [Flint](https://github.com/lcy362/flint)

## जहाँ एजेंट सबसे उपयोगी है: मैनुअल मोड

मैनुअल मोड पाइपलाइन को चेकपॉइंट पर रोकता है: एजेंट आर्टिफ़ैक्ट मैनिफ़ेस्ट पढ़ता है, फ़ाइल को वहीं संपादित करता है, दिखाता है कि कौन-से आगे के चरण दोबारा चलेंगे, और पुष्टि करता है। "वाचन निखारो" एक ही अनुरोध बन जाता है।

- [मैनुअल मोड गाइड](https://video.lichuanyang.top/hi/guides/manual-mode)

## तीनों में अंतर

- AGENTS.md — इस प्रोजेक्ट का कोड बदलने के लिए
- कौशल-सेट — इस प्रोजेक्ट को चलाने के लिए
- यह पृष्ठ — साइट द्वारा उद्धृत आधिकारिक सारांश

## अभी शुरू करें

एजेंट ज़रूरी नहीं: वेब Studio में इंस्टॉल नहीं चाहिए, और स्व-होस्टेड संस्करण सबसे सक्षम है।

- [स्व-होस्टिंग गाइड](https://video.lichuanyang.top/hi/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/hi/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/hi/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top