> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fa)

> ⚠️ **Ang pahinang ito ay nailipat. Ang opisyal na website ay nagbibigay ng nilalamang ito sa:** [Agnes Model API Guide](https://video.lichuanyang.top/tl/api-docs)。对应 wiki 页面：[[API-Docs.tl]]。
> 🔗 **New official page:** https://video.lichuanyang.top/tl/api-docs

# Agnes Model API Guide

Direktang tawagan ang Agnes video model sa pamamagitan ng HTTP — walang third-party tools, kasama ang kumpletong Python examples

## Mga Kinakailangan

Bago tawagan ang API, kailangan mo ng:

- Isang valid na Agnes API Key (kunin mula sa Agnes Cloud Platform)
- Pangunahing kaalaman sa HTTP requests (may Python examples, gumagana sa anumang language)

## API Endpoint

Authentication — Ang lahat ng API requests ay nangangailangan ng Bearer Token authentication sa header:

## Request Body

Magpadala ng POST request na may sumusunod na JSON parameters:

| Parameter | Type | Kinakailangan | Description |
| --- | --- | --- | --- |
| string | string | Oo | Video description text (English o Chinese), inirerekomendang 20-200 chars |
| number | string | Hindi | Tagal ng video sa segundo, default 5, range 3-30 |
| string | string | Hindi | Resolution: 720p / 1080p, default 1080p |
| string | string | Hindi | Video style: cinematic / anime / realistic / abstract |
| boolean | string | Hindi | Bumuo ng AI narration, default false |
| string | string | Hindi | Wika ng narration: zh / en / ja / ko atbp., nangangailangan ng narration=true |
| boolean | string | Hindi | Bumuo ng subtitles, default false |

## Kumpletong Python Example

Isang kumpletong Python example — mag-submit ng task, i-poll ang status, kunin ang video:

Ayaw mong sumulat ng code? — Lahat ng API calls sa itaas — authentication, parameter assembly, status polling, error retries — ay hawak na para sa iyo ng Agnes Video Generator. Buksan lang ang iyong browser, i-type ang iyong ideya, at bumuo ng videos sa isang click. Ito ang pinakasimpleng paraan upang gamitin ang Agnes video model.

## Official Resources

- Official page: https://video.lichuanyang.top/tl/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top