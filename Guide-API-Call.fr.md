> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fa)

> ⚠️ **Cette page a été déplacée. Le site officiel propose désormais ce contenu à cette adresse :** [Guide API du modèle Agnes](https://video.lichuanyang.top/fr/api-docs)。对应 wiki 页面：[[API-Docs.fr]]。
> 🔗 **New official page:** https://video.lichuanyang.top/fr/api-docs

# Guide API du modèle Agnes

Appelez le modèle vidéo Agnes directement via HTTP.

## Prérequis

Avant d'appeler l'API, vous avez besoin de :

- Une clé API Agnes valide
- Connaissances HTTP de base

## Point de terminaison API

Authentification — Toutes les requêtes nécessitent une authentification Bearer Token :

## Corps de la requête

Envoyez une requête POST avec les paramètres JSON suivants :

| Paramètre | Type | Requis | Description |
| --- | --- | --- | --- |
| string | string | Oui | Texte de description vidéo |
| number | string | Non | Durée en secondes |
| string | string | Non | Résolution : 720p / 1080p |
| string | string | Non | Style vidéo |
| boolean | string | Non | Générer une narration IA |
| string | string | Non | Langue de narration |
| boolean | string | Non | Générer des sous-titres |

## Exemple Python complet

Un exemple Python complet :

Pas envie de coder ? — Agnes Video Generator gère tout cela pour vous.

## Official Resources

- Official page: https://video.lichuanyang.top/fr/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top