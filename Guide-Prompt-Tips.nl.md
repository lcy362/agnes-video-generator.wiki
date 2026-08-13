> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fa)

# Prompts schrijven voor de vijf modi

Tekst, creatieve lange video, manuscriptvideo, poëzievideo en presentator — elk op zijn eigen manier

Voordat je een prompt schrijft, bedenk eerst welke modus je wilt gebruiken: text-to-video (beschrijving van één clip, eventueel met een referentiebeeld om het onderwerp vast te zetten), creatieve lange video (verhaallijn + scènelijst), manuscriptvideo (volledig manuscript automatisch opgesplitst), poëzievideo (origineel gedicht zin voor zin opgesplitst om beelden te genereren) of digitale presentator (referentiefiguur + voice-overscript, spraak en ondertitels automatisch gegenereerd, zie 「Voice-over en ondertitels」). De vijf modi hebben elk een andere schrijffocus, hieronder leggen we ze één voor één uit. Alle modi gelden dezelfde beperkingen: ongeveer 16 requests/minuut, maximaal 720p, één scène maximaal 20 seconden.

> 📖 **Official page:** [Prompts schrijven voor de vijf modi](https://video.lichuanyang.top/nl/guides/prompt-tips)
> 🔗 **原文链接：** https://video.lichuanyang.top/nl/guides/prompt-tips

## Vijf modi, vijf manieren

Elke modus heeft een eigen aanpak.

| Mode | What to write | Try an example |
| --- | --- | --- |
| Tekst naar video (een alinea) | Beschrijf de scène in een alinea: onderwerp, actie, omgeving, licht. Schrijf zoals een voice-over. Om het onderwerp vast te zetten, voeg je een referentiebeeld toe (beeld naar video). | Voorbeeld: een eenvoudige tekstvideo |
| Creatieve lange video (multi-shot) | Eén zin voor het verhaal, daarna een lijst per scène: tijd, plaats, aanwezig, actie, sfeer. Het model maakt elke scène en koppelt ze. | Voorbeeld: creatieve lange video |
| Manuscriptvideo (lang) | Plak het hele artikel of manuscript: AI splitst op leestijd, genereert beelden per deel en voegt daarna één stem en ondertitels toe voordat het wordt samengevoegd. Ideaal voor uitleg en cursusinhoud. | Voorbeeld: manuscriptvideo |
| Poëzievideo | Voer een gedicht in, AI splitst regel voor regel: de originele versregel wordt voorgelezen en ondertiteld, beelden ontstaan uit de betekenis van elke regel en worden samengevoegd tot een sfeervolle korte film. Ideaal voor klassieke poëzie en sfeeranimatie. | Voorbeeld: poëzievideo |
| Digitale presentator | Een referentiegezicht plus een voorgelezen tekst. De stem en de ondertitels zijn automatisch. Goed voor uitleg en nieuws. | Voorbeeld: presentator |

## Algemene schrijftips

**Schrijf concreet**

Maak van vage woorden een beeld. Niet 'mooie', maar een concrete omschrijving.

**Eén zin, één scène**

Scheid scène en ritme met een punt of puntkomma. Eén actie per zin. Niet drie momenten in één zin.

**Vermeld licht en hoek**

Geef de lichtbron, het contrast, de scherptediepte en de camerahoek op. Bij goed licht stijgt de kwaliteit snel.

**Bepaal de stijl in de eerste zin**

Zet in de eerste zin de stijl van de hele video: neon cyberpunk, aquarel. Daarna blijven alle scènes gelijk.

## Veelgemaakte fouten

- **Te veel scènes in één prompt** — Explosie, achtervolging en liefde in één zin. Het model kiest willekeurig en het resultaat is rommelig. Schrijf één scène per keer.
- **Alleen woorden** — 'Mooi' is een oordeel, geen opdracht. Maak er licht, compositie en actie van.
- **Het onderwerp vasthouden** — Als het gezicht elke scène verandert, is het onderwerp niet vastgelegd. Gebruik een referentiebeeld.

## Probeer de demo

Schrijf een regel volgens de tips en voeg die in de demo.

- [Demo openen →](https://video.lichuanyang.top/nl/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/nl/guides/prompt-tips
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top