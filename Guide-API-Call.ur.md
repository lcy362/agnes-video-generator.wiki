> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fa)

> ⚠️ **یہ صفحہ منتقل ہو گیا ہے۔ سرکاری ویب سائٹ اب یہ مواد یہاں پیش کرتی ہے:** [Agnes ماڈل API گائیڈ](https://video.lichuanyang.top/ur/api-docs)。对应 wiki 页面：[[API-Docs.ur]]。
> 🔗 **New official page:** https://video.lichuanyang.top/ur/api-docs

# Agnes ماڈل API گائیڈ

Agnes ویڈیو ماڈل کو براہ راست HTTP کے ذریعے کال کریں — کسی تھرڈ پارٹی ٹول کی ضرورت نہیں، مکمل Python مثالیں شامل

## پہلے سے درکار شرائط

API کال کرنے سے پہلے آپ کو درکار ہے:

- ایک درست Agnes API کلید (Agnes کلاؤڈ پلیٹ فارم سے حاصل کریں)
- بنیادی HTTP درخواست کی معلومات (Python مثالیں فراہم کی گئی ہیں، کوئی بھی زبان چل سکتی ہے)

## API اینڈ پوائنٹ

تصدیق — تمام API درخواستوں کے لیے ہیڈر میں Bearer Token تصدیق درکار ہے:

## درخواست باڈی

درج ذیل JSON پیرامیٹرز کے ساتھ POST درخواست بھیجیں:

| پیرامیٹر | قسم | درکار | تفصیل |
| --- | --- | --- | --- |
| string | string | جی ہاں | ویڈیو کی وضاحت کا متن (انگریزی یا چینی)، تجویز کردہ 20-200 حروف |
| number | string | نہیں | ویڈیو کا دورانیہ سیکنڈوں میں، ڈیفالٹ 5، حد 3-30 |
| string | string | نہیں | ریزولوشن: 720p / 1080p، ڈیفالٹ 1080p |
| string | string | نہیں | ویڈیو اسٹائل: cinematic / anime / realistic / abstract |
| boolean | string | نہیں | AI وائس اوور بنائیں، ڈیفالٹ false |
| string | string | نہیں | وائس اوور کی زبان: zh / en / ja / ko وغیرہ، narration=true درکار ہے |
| boolean | string | نہیں | سب ٹائٹلز بنائیں، ڈیفالٹ false |

## مکمل Python مثال

ایک مکمل Python مثال — ٹاسک جمع کریں، اسٹیٹس پول کریں، ویڈیو حاصل کریں:

کیا آپ کوڈ نہیں لکھنا چاہتے؟ — مذکورہ بالا تمام API کالز — تصدیق، پیرامیٹر اسمبلی، اسٹیٹس پولنگ، خرابی پر دوبارہ کوشش — Agnes Video Generator پہلے ہی آپ کے لیے سنبھال لیتا ہے۔ بس اپنا براؤزر کھولیں، اپنا آئیڈیا لکھیں اور ایک کلک پر ویڈیوز بنائیں۔ Agnes ویڈیو ماڈل استعمال کرنے کا یہ آسان ترین طریقہ ہے۔

## Official Resources

- Official page: https://video.lichuanyang.top/ur/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top