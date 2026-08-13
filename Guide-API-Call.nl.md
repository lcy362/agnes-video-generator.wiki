> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fa)

> ⚠️ **Deze pagina is verplaatst. De officiële website biedt deze inhoud nu aan op:** [Agnes model API-handleiding](https://video.lichuanyang.top/nl/api-docs)。对应 wiki 页面：[[API-Docs.nl]]。
> 🔗 **New official page:** https://video.lichuanyang.top/nl/api-docs

# Agnes model API-handleiding

Roep het Agnes-videomodel direct aan via HTTP.

## Vereisten

Voordat u de API aanroept, heeft u nodig:

- Een geldige Agnes API-sleutel
- Basiskennis van HTTP

## API-eindpunt

Authenticatie — Alle API-verzoeken vereisen Bearer Token-authenticatie:

## Verzoekbody

Stuur een POST-verzoek met de volgende JSON-parameters:

| Parameter | Type | Vereist | Beschrijving |
| --- | --- | --- | --- |
| string | string | Ja | Videobeschrijvingstekst |
| number | string | Nee | Videoduur in seconden |
| string | string | Nee | Resolutie: 720p / 1080p |
| string | string | Nee | Videostijl |
| boolean | string | Nee | AI-narratie genereren |
| string | string | Nee | Narratietaal |
| boolean | string | Nee | Ondertitels genereren |

## Compleet Python-voorbeeld

Een compleet Python-voorbeeld:

Geen zin om code te schrijven? — Agnes Video Generator doet dit allemaal voor u.

## Official Resources

- Official page: https://video.lichuanyang.top/nl/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top