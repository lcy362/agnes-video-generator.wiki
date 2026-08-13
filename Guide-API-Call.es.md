> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fa)

> ⚠️ **Esta página se ha movido. El sitio web oficial ahora ofrece este contenido en:** [Guía de API del modelo Agnes](https://video.lichuanyang.top/es/api-docs)。对应 wiki 页面：[[API-Docs.es]]。
> 🔗 **New official page:** https://video.lichuanyang.top/es/api-docs

# Guía de API del modelo Agnes

Llama al modelo de video Agnes directamente vía HTTP.

## Requisitos previos

Antes de llamar a la API, necesitas:

- Una clave API de Agnes válida
- Conocimientos básicos de HTTP

## Endpoint de la API

Autenticación — Todas las solicitudes requieren autenticación Bearer Token:

## Cuerpo de la solicitud

Envía una solicitud POST con los siguientes parámetros JSON:

| Parámetro | Tipo | Requerido | Descripción |
| --- | --- | --- | --- |
| string | string | Sí | Texto de descripción del video |
| number | string | No | Duración en segundos |
| string | string | No | Resolución: 720p / 1080p |
| string | string | No | Estilo de video |
| boolean | string | No | Generar narración IA |
| string | string | No | Idioma de narración |
| boolean | string | No | Generar subtítulos |

## Ejemplo completo en Python

Un ejemplo completo en Python:

¿No quieres programar? — Agnes Video Generator hace todo esto por ti.

## Official Resources

- Official page: https://video.lichuanyang.top/es/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top