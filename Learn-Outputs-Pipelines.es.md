> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.fa)

# ¿Qué puede hacer el vídeo IA? Siete tipos de resultados y pipelines completos

AI video is far more than "making images move" — from short dramas to digital humans, seven output types, each with different tool combinations and pipelines.

**AI video output types** can be divided into seven categories: short dramas, template shorts, corporate promos, poetry animations, e-commerce videos, digital human broadcasts, and educational animations.

> 📝 **Author's note: ** Tool matching and pipeline breakdowns come from the Agnes Video Generator project author's hands-on practice. Model capability judgments are based on official papers and actual testing.

> 📖 **Official page:** [¿Qué puede hacer el vídeo IA? Siete tipos de resultados y pipelines completos](https://video.lichuanyang.top/es/learn/outputs-pipelines)
> 🔗 **原文链接：** https://video.lichuanyang.top/es/learn/outputs-pipelines

## 1. Seven Output Types at a Glance

| Output Type | Recommended Tools | Pipeline | Key Points |
| --- | --- | --- | --- |
| Short dramas | Industrial online (Kling/Seedance/Sora), open-source + ComfyUI | Text-to-video → Segments → Editing → Narration → Final | Cross-shot consistency needed |
| Template shorts | Seedance/Kling templates, ReCamMaster, CosmicMan | Template → Upload photo/video → Auto-generate → Share | Template engine core |
| Corporate promos / Ads | Industrial (Kling/Sora), Agnes for single shots | Storyboard → Per-shot generation → Narration → Edit → Brand | Quality over speed |
| Poetry / Artistic animation | Agnes excels at nature slow-mo; open-source for artistic | Poetry mood → Per-line generation → AE/CapCut text+music → Final | Independent shots, no consistency needed |
| E-commerce videos | Industrial + Agnes; Wan2.1 with product images | Product photo → Image-to-video → Subtitles → BGM → Output | 5–15s per clip |
| Digital human broadcast | HeyGen/Synthesia/D-ID; MoneyPrinterTurbo | Script → Avatar/voice → Generate → Overlay B-roll → Export | Agnes Video Generator incluye modo de presentador digital (un solo avatar); los avatares múltiples necesitan plataformas externas |
| Educational animations | Seedance/Kling + open-source + storyboards | Lesson script → Per-point animation → Narration → Subtitles → Output | Mixed long/short shots |

## 2. Universal Pipeline: 11 Stages

All AI video goes through an 11-stage universal pipeline. Differences lie in which stages are emphasized.

① Requirements → → ② Script/Storyboard → → ③ Style/Character → → ④ Assets → → ⑤ Per-shot Generation → → ⑥ Enhancement → → ⑦ Narration (TTS) → → ⑧ BGM/SFX → → ⑨ Editing → → ⑩ Subtitles/FX → → ⑪ Export

## 3. Type × Tool × Pipeline Matching

- **Short Dramas** — Needs cross-shot consistency and longer timelines. Use industrial platforms for segment generation + continuation, open-source models with ComfyUI. Agnes suits individual atmosphere shots.
- **Template Shorts** — Depends on template engines. Seedance/Kling have built-in templates; ReCamMaster/CosmicMan for skeleton-driven animation. Agnes is not suited for this type.
- **Corporate Promos / Ads** — Quality over speed. Industrial platforms for main shots, Agnes for single-shot materials. Pipeline: storyboard → generation → narration → editing → brand overlay.
- **Poetry / Artistic Animation** — Each shot independent, no cross-shot consistency needed — Agnes Video Generator's strength. Nature slow-motion and artistic visuals are its best scenarios.
- **E-Commerce Videos** — 5–15 seconds per clip. Agnes image-to-video animates product photos. Zero-cost entry point.
- **Digital Human Broadcast** — Agnes Video Generator incluye un modo «Presentador digital»: una imagen de referencia de avatar genera un vídeo de locución (imagen → imagen-a-vídeo en bucle → voz TTS → subtítulos). Para múltiples avatares o bibliotecas de movimientos, usa plataformas como HeyGen/Synthesia/D-ID.
- **Educational Animations** — Mix of long and short shots. Generate animations per knowledge point, add narration and subtitles.

## 4. Agnes Video Generator's Best Output Types

En resumen: Agnes Video Generator destaca en **tomas promocionales, animación poética, material de e-commerce, tomas de cortos y presentador digital** — tomas independientes, un solo avatar, hasta 4–12 segundos. El estilo anime intenso y la consistencia de múltiples personajes requieren herramientas externas.

## 5. FAQ

**What can AI video do?**

Seven categories: short dramas, templates, promos, poetry animation, e-commerce, digital humans, education.

**What output types exist?**

Short dramas, template shorts, promos, poetry animation, e-commerce, digital humans, education. Each has different tool requirements.

**Steps to make AI video?**

11-stage pipeline: requirements → script → style → assets → generation → enhancement → narration → BGM → editing → subtitles → export.

**Can I make AI video without CapCut?**

CapCut is downstream editing; AI tools are upstream production. They work best combined, but short videos can be produced directly.

**Is AI video good for beginners?**

Absolutely. Free tools like Agnes Video Generator offer zero barrier — three steps to your first video.

**What can Agnes Video Generator make?**

Best at promo shots, poetry animation, e-commerce, single drama shots — under 4–12 seconds, no consistency needed.

## ¿Qué sigue?

- Haven't read part 1? Start with [AI Video Tools Complete Guide →](https://video.lichuanyang.top/es/learn/tools)
- Want cost details? Read part ③ [AI Video Production Cost Revealed →](https://video.lichuanyang.top/es/learn/cost-control)
- Ready to start? [Generate your first video free →](https://video.lichuanyang.top/es/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/es/learn/outputs-pipelines
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top