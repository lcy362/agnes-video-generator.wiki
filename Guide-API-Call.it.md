> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fa)

> ⚠️ **Questa pagina è stata spostata. Il sito ufficiale ora offre questo contenuto a:** [Guida API modello Agnes](https://video.lichuanyang.top/it/api-docs)。对应 wiki 页面：[[API-Docs.it]]。
> 🔗 **New official page:** https://video.lichuanyang.top/it/api-docs

# Guida API modello Agnes

Chiama il modello video Agnes direttamente via HTTP.

## Prerequisiti

Prima di chiamare l'API, hai bisogno di:

- Una chiave API Agnes valida
- Conoscenza base HTTP

## Endpoint API

Autenticazione — Tutte le richieste richiedono autenticazione Bearer Token:

## Corpo richiesta

Invia una richiesta POST con i seguenti parametri JSON:

| Parametro | Tipo | Obbligatorio | Descrizione |
| --- | --- | --- | --- |
| string | string | Sì | Testo descrizione video |
| number | string | No | Durata in secondi |
| string | string | No | Risoluzione: 720p / 1080p |
| string | string | No | Stile video |
| boolean | string | No | Genera narrazione IA |
| string | string | No | Lingua narrazione |
| boolean | string | No | Genera sottotitoli |

## Esempio Python completo

Un esempio Python completo:

Non vuoi programmare? — Agnes Video Generator fa tutto questo per te.

## Official Resources

- Official page: https://video.lichuanyang.top/it/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top