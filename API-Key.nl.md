> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# Gratis Agnes AI API-sleutel verkrijgen — Complete gids

Alle AI-mogelijkheden van Agnes Video Generator draaien op de gratis Agnes API. Registreer in 3 minuten, configureer op drie manieren en start met het maken van AI-video's tegen nul kosten.

> 📖 **Official page:** [Gratis Agnes AI API-sleutel verkrijgen — Complete gids](https://video.lichuanyang.top/nl/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/nl/guides/api-key

## Zo verkrijg je de sleutel

1. **Open de registratiepagina**

Ga naar platform.agnes-ai.com en registreer met je e-mail — volledig gratis, geen creditcard nodig.
2. **Open het sleutelbeheer**

Na het inloggen vind je "API Key" of "Sleutelbeheer" in de console.
3. **Maak en kopieer je sleutel**

Klik op aanmaken en kopieer je API-sleutel — een lange reeks letters en cijfers. Bewaar hem op een veilige plek.
4. **Begin gratis te gebruiken**

Plak de sleutel in de webinterface of stel hem in als omgevingsvariabele, en genereer onbeperkt gratis video's. (max. 16 API-aanvraag per minuut)

## Drie manieren om te configureren

Kies er één — beginners starten met methode 1.

### Methode 1: plakken in de webinterface (aanbevolen voor beginners)

Open na het starten http://localhost:8765, plak de sleutel in het veld bovenaan en sla op — direct effect.


### Methode 2: omgevingsvariabele AGNES_API_KEY

Geschikt voor Docker en serverinstallaties — de sleutel verschijnt nooit in de interface.

```bash
export AGNES_API_KEY="your-api-key"
# Of vóór het startcommando:
AGNES_API_KEY=your-api-key ./start.sh
```

### Methode 3: instellen via API

Gelijk aan invullen in de webinterface — handig voor scriptmatige configuratie.

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## Zo controleer je of de sleutel werkt

- Sla op en begin te genereren — bij een foute sleutel geeft de generatie een 401-fout.
- Kopieer geen extra spaties rond de sleutel; een losse spatie breekt de authenticatie.

## Waar je de sleutel kunt gebruiken

- Online demo op de officiële website (zonder installatie — sleutel plakken en gaan)
- Lokaal geïnstalleerde Agnes Video Generator (zie de self-hostinggids)
- Webstudio (scènes in je browser samenstellen)
- Directe Agnes API-aanroepen (zie de API-documentatie en aanroepgids)

## In 3 minuten klaar — begin nu

Met de sleutel op zak is de officiële online demo de snelste manier om te testen — geen software installeren.

[Open de online demo →](https://video.lichuanyang.top/nl/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/nl/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top