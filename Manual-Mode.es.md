> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fa)

# Guía del modo manual

Pausa en los puntos de control para revisar o refinar artefactos — auto para el vibe, manual para salida precisa.

Agnes Video Generator ahora ofrece un modo manual: el modo automático ejecuta todo el pipeline de una vez, ideal para «dame una idea y genera por vibe». El modo manual pausa en los puntos de control elegidos, dejándote confirmar, modificar o regenerar artefactos intermedios — ideal para trabajos con un resultado claro, y puedes entregar artefactos a IA externa más potente u otras herramientas para mejorar el resultado.

> 📖 **Official page:** [Guía del modo manual](https://video.lichuanyang.top/es/guides/manual-mode)
> 🔗 **原文链接：** https://video.lichuanyang.top/es/guides/manual-mode

## Modo automático vs modo manual

Ambos modos comparten el mismo pipeline; la única diferencia es si te detienes a inspeccionar en el camino:

### Modo automático — vibe video generating

Introduce una idea y todo el pipeline corre de una vez: storyboard → referencias → clips → narración → subtítulos → final, sin intervención.

- Ideal para generar por vibe desde una idea (vibe video generating)
- Cero trabajo manual, salida con un clic
- Cierto azar en los resultados — genial para explorar ideas

### Modo manual — precise output

Pausa en los puntos de control para confirmar o refinar cada artefacto. Ajusta el storyboard, pule la narración, corrige subtítulos, refina clips — o entrega los artefactos a IA externa más potente y reintroduce el resultado.

- Ideal para expectativas de salida claramente definidas
- Cada etapa se puede previsualizar, modificar o regenerar
- Funciona con IA externa más potente / ffmpeg / PIL

## Dónde pausa el modo manual

Los puntos de pausa difieren según el tipo de tarea: los vídeos largos creativos (creative) admiten puntos de control finos — cada etapa que produce un artefacto puede pausar ; manuscrito, poesía, presentador y otros tipos usan los puntos estándar. Marca los puntos que desees al crear la tarea:

### Puntos de control finos (Vídeo creativo)

- **Análisis de imagen image_analysis** — Analizar referencias e imágenes finales
- **Historia story** — Generar la trama
- **Guion script** — Generar el storyboard y el texto de narración
- **Referencia de personaje character_ref** — Generar la imagen de referencia del personaje
- **Prompts de imágenes finales end_frame_prompts** — Generar prompts de imágenes finales para cada escena
- **Imágenes finales end_frame_gen** — Pre-generar imágenes finales
- **Clips videos** — Previsualizar y refinar el clip de cada escena
- **Narración audio** — Escuchar la voz en off; pulir el texto antes de resintetizar si es necesario
- **Subtítulos subtitle** — Revisar el tiempo y los saltos de línea
- **Final final** — Confirmar el vídeo final compuesto

### Puntos de control estándar (Manuscrito / Poesía / Presentador)

- **Storyboard scenes** — Revisar u optimizar el guion, las descripciones visuales y el texto de narración
- **Referencias references** — Revisar la imagen de referencia del personaje (presentador)
- **Clips videos** — Previsualizar y refinar el clip de cada escena
- **Narración audio** — Escuchar la voz en off; pulir el texto antes de resintetizar si es necesario
- **Subtítulos subtitle** — Revisar el tiempo y los saltos de línea
- **Final final** — Confirmar el vídeo final compuesto

## Cuatro formas de tratar un artefacto

En pausa, elige una forma de tratar el artefacto actual:

- **🤖 La IA lo modifica por mí** — Escribe una petición (p. ej. «hacer la escena 2 más cinematográfica»), el modelo modifica, revisa el diff y aplica.
- **✏️ Lo edito yo** — Copia la ruta del artefacto, edítalo localmente (JSON / subtítulos / imágenes / vídeo) y pulsa «modificado, continuar».
- **🤝 Agente externo** — Copia el prompt de colaboración a un agente local más potente (p. ej. TraeCode / CodeBuddy CLI), reintroduce el resultado y continúa.
- **💻 Editor en línea** — Edita los artefactos de texto (guion / narración / subtítulos) directamente en el editor, compáralos con el original en cualquier momento, guarda y continúa.

## Solo se reejecutan los pasos afectados

Tras una modificación, el sistema reejecuta con precisión según el grafo de dependencias de artefactos: cambiar la narración → solo audio/subtítulos/final; cambiar descripciones visuales → solo referencias/vídeos/final. Los artefactos no afectados se conservan tal cual.

## Cambia en cualquier momento

Una tarea automática pasa a manual en un clic (pausa en el siguiente punto seguro); una tarea manual en pausa vuelve a automática (borra los puntos de pausa y termina de inmediato).

## ¿Cómo elegir: automático o manual?

No hay una única respuesta — elige lo que encaje:

- Salida rápida y exploración de ideas → modo automático, generación por vibe
- Expectativas claras de imagen / estilo / voz → modo manual, ajuste fino de cada artefacto
- Resultado por encima del valor por defecto del modelo → modo manual + IA externa más potente o herramientas

## Puntos de pausa por defecto

Los puntos de pausa por defecto se rellenan automáticamente según el tipo de tarea al crearla (se pueden añadir/quitar; los no marcados pasan automáticamente):

- Vídeo creativo: historia, guion, referencia de personaje, clips, subtítulos
- Manuscrito / Poesía: storyboard, clips, subtítulos
- Presentador: storyboard, clips

## Dónde no se admite el modo manual

Los tipos texto-a-vídeo simple (toma única) e imagen simple no admiten el modo manual (los artefactos solo se listan tras finalizar).

## Reutiliza tus propios Skills

Cuanto más trabajas en modo manual, más se repiten tus prompts, scripts y flujos. Conviértelos en Skills reutilizables para que tu proceso y tus hábitos se apliquen a cualquier agente o herramienta de IA.

Flint — un gestor de Skills de IA de código abierto, local-first, del mismo autor — centraliza, etiqueta, deduplica e implementa tus Skills en cualquier directorio de agente o proyecto mediante symlink/copia. Tus archivos, tus activos — nunca bloqueados.

- [Explora Flint en GitHub](https://github.com/lcy362/flint)

## Empezar a crear

La demo en línea usa el modo automático; el modo manual es una función de escritorio — descárgala y elige «Manual» al crear una tarea para vivir las pausas de control.

- [Abrir la demo en línea](https://video.lichuanyang.top/es/demo)
- [Descargar versión de escritorio](https://github.com/lcy362/agnes-video-generator)

## Official Resources

- Official page: https://video.lichuanyang.top/es/guides/manual-mode
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top