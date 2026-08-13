> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fa)

# Narración y subtítulos: cómo añadir voz a los vídeos de IA

El modo presentador incluye voz TTS y sincronización de labios integradas; el texto-a-vídeo normal requiere añadir narración y subtítulos por tu cuenta.

Una pregunta frecuente al empezar: ¿los vídeos generados por IA vienen con narración automática? ¿Tengo que añadir los subtítulos yo mismo? La respuesta depende del modo de generación que uses. El modo presentador genera la voz y la sincronización de labios automáticamente dentro del modelo. En cambio, el texto-a-vídeo normal solo produce imagen — sin narración, sin subtítulos. Esta guía explica ambos casos y dónde añadir los subtítulos.

> 📖 **Official page:** [Narración y subtítulos: cómo añadir voz a los vídeos de IA](https://video.lichuanyang.top/es/guides/narration-subtitles)
> 🔗 **原文链接：** https://video.lichuanyang.top/es/guides/narration-subtitles

## Modo presentador: una imagen de referencia basta para un vídeo narrado

El modo presentador solo necesita una imagen de referencia de una persona digital para producir un vídeo de una persona hablando. La narración se genera automáticamente con el TTS integrado y la sincronización de labios se gestiona dentro del modelo — sin grabación adicional ni ajuste manual. Ten en cuenta: las escenas de varios personajes y las bibliotecas de movimiento avanzadas están en plataformas externas como HeyGen, Synthesia o D-ID, y no forman parte del modo presentador aquí.

> 💡 Consejo: una imagen de presentador y el TTS integrado son suficientes — no necesitas herramientas de voz adicionales.

## Texto-a-vídeo normal: sin narración por defecto

Si simplemente conviertes un prompt de texto en un vídeo y nadie habla en el encuadre, el resultado no tiene voz automática ni subtítulos. Solo obtienes imagen limpia y te encargas tú de la narración y los subtítulos en tu herramienta de edición. Ten también en cuenta los límites: hasta 15–20 segundos por clip, resolución 720p y límite de velocidad de 16 peticiones por minuto.

## ¿Cómo añado subtítulos?

Los clips de texto-a-vídeo normal no tienen subtítulos: añádelos tras la exportación con un editor como CapCut, Premiere o similar. Si quieres subtítulos integrados, cambia al modo presentador — los vídeos de este modo incluyen subtítulos sincronizados con la narración.

## Pruébalo en la demo

Tanto la demo en línea como Studio ofrecen una entrada al modo presentador, y /api-docs expone toda la API. Genera ahora un vídeo narrado a partir de una sola imagen.

- [Probar la demo](https://video.lichuanyang.top/es/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/es/guides/narration-subtitles
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top