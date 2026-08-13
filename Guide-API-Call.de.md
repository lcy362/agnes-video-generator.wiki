> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fa)

> ⚠️ **Diese Seite wurde verschoben. Die offizielle Website stellt diesen Inhalt nun hier bereit:** [Agnes Modell-API-Anleitung](https://video.lichuanyang.top/de/api-docs)。对应 wiki 页面：[[API-Docs.de]]。
> 🔗 **New official page:** https://video.lichuanyang.top/de/api-docs

# Agnes Modell-API-Anleitung

Rufen Sie das Agnes-Videomodell direkt per HTTP auf.

## Voraussetzungen

Bevor Sie die API aufrufen, benötigen Sie:

- Einen gültigen Agnes API Key
- Grundlegende HTTP-Kenntnisse

## API-Endpunkt

Authentifizierung — Alle API-Anfragen benötigen Bearer-Token-Authentifizierung:

## Anfrage-Body

Senden Sie eine POST-Anfrage mit folgenden JSON-Parametern:

| Parameter | Typ | Erforderlich | Beschreibung |
| --- | --- | --- | --- |
| string | string | Ja | Videobeschreibungstext |
| number | string | Nein | Videodauer in Sekunden |
| string | string | Nein | Auflösung: 720p / 1080p |
| string | string | Nein | Videostil |
| boolean | string | Nein | KI-Erzählung generieren |
| string | string | Nein | Erzählsprache |
| boolean | string | Nein | Untertitel generieren |

## Vollständiges Python-Beispiel

Ein vollständiges Python-Beispiel:

Keine Lust zu programmieren? — Agnes Video Generator übernimmt all das für Sie.

## Official Resources

- Official page: https://video.lichuanyang.top/de/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top