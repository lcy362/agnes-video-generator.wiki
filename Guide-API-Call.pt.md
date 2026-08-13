> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fa)

> ⚠️ **Esta página foi movida. O site oficial agora oferece este conteúdo em:** [Guia da API do modelo Agnes](https://video.lichuanyang.top/pt/api-docs)。对应 wiki 页面：[[API-Docs.pt]]。
> 🔗 **New official page:** https://video.lichuanyang.top/pt/api-docs

# Guia da API do modelo Agnes

Chame o modelo de vídeo Agnes diretamente via HTTP.

## Pré-requisitos

Antes de chamar a API, você precisa:

- Uma chave API Agnes válida
- Conhecimento básico de HTTP

## Endpoint da API

Autenticação — Todas as solicitações requerem autenticação Bearer Token:

## Corpo da solicitação

Envie uma solicitação POST com os seguintes parâmetros JSON:

| Parâmetro | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| string | string | Sim | Texto de descrição do vídeo |
| number | string | Não | Duração em segundos |
| string | string | Não | Resolução: 720p / 1080p |
| string | string | Não | Estilo do vídeo |
| boolean | string | Não | Gerar narração IA |
| string | string | Não | Idioma da narração |
| boolean | string | Não | Gerar legendas |

## Exemplo completo em Python

Um exemplo completo em Python:

Não quer programar? — O Agnes Video Generator faz tudo isso para você.

## Official Resources

- Official page: https://video.lichuanyang.top/pt/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top