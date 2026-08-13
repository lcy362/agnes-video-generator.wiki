> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fa)

# Narração e legendas: como adicionar voz aos vídeos de IA

O modo apresentador traz voz TTS e sincronização de lábios integradas; o texto-para-vídeo comum exige que você adicione narração e legendas por conta própria.

Uma pergunta comum para quem começa: os vídeos gerados por IA vêm com narração automática? Preciso adicionar legendas eu mesmo? A resposta depende do modo de geração que você usa. O modo apresentador gera voz e sincronização de lábios automaticamente dentro do modelo. Já o texto-para-vídeo comum produz apenas imagem — sem narração, sem legendas. Este guia explica os dois casos e onde adicionar as legendas.

> 📖 **Official page:** [Narração e legendas: como adicionar voz aos vídeos de IA](https://video.lichuanyang.top/pt/guides/narration-subtitles)
> 🔗 **原文链接：** https://video.lichuanyang.top/pt/guides/narration-subtitles

## Modo apresentador: uma imagem de referência basta para um vídeo narrado

O modo apresentador precisa apenas de uma imagem de referência de uma pessoa digital para produzir um vídeo de uma pessoa falando. A narração é gerada automaticamente pelo TTS integrado e a sincronização de lábios é tratada dentro do modelo — sem gravação extra ou alinhamento manual. Observação: cenas com vários personagens e bibliotecas de movimento avançadas estão em plataformas externas como HeyGen, Synthesia ou D-ID, e não fazem parte do modo apresentador aqui.

> 💡 Dica: uma imagem de apresentador mais o TTS integrado são suficientes — não precisa de ferramentas de voz adicionais.

## Texto-para-vídeo comum: sem narração por padrão

Se você apenas transforma um prompt de texto em vídeo e ninguém fala no quadro, o resultado não terá voz automática nem legendas. Você recebe apenas imagem limpa e cuida da narração e das legendas no seu editor. Observe também os limites de geração: até 15–20 segundos por clipe, resolução 720p e limite de taxa de 16 solicitações por minuto.

## Como adicionar legendas?

Clipes de texto-para-vídeo comum não têm legendas: adicione-as após a exportação com um editor como CapCut, Premiere ou similar. Se quiser legendas integradas, mude para o modo apresentador — os vídeos desse modo vêm com legendas sincronizadas com a narração.

## Experimente na demo

Tanto a demo online quanto o Studio oferecem uma entrada para o modo apresentador, e o /api-docs expõe toda a API. Gere agora um vídeo narrado a partir de uma única imagem.

- [Experimentar a demo](https://video.lichuanyang.top/pt/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/pt/guides/narration-subtitles
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top