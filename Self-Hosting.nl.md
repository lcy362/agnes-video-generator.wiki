> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fa)

# Self-hostinggids — 4 gratis manieren om de AI-videogenerator te draaien

Draai Agnes Video Generator op je eigen computer of server: handmatig, Docker, npm of AI-agent — kies er een, volledig gratis, zonder GPU.

> 📖 **Official page:** [Self-hostinggids — 4 gratis manieren om de AI-videogenerator te draaien](https://video.lichuanyang.top/nl/guides/self-hosting)
> 🔗 **原文链接：** https://video.lichuanyang.top/nl/guides/self-hosting

## Systeemvereisten

Controleer deze vereisten vóór de installatie (overslaan met Docker — de image bevat alle afhankelijkheden):

- Python 3.10+ (vereist voor de handmatige en npm-methode)
- ffmpeg (alleen handmatige methode; Docker en npm leveren het mee)
- Node.js 18+ (alleen npm-methode)
- Git (om de repository te klonen)
- Geen GPU, geen groot geheugen nodig — alle AI-berekeningen gebeuren in de cloud, een gewone laptop is genoeg

## Vier installatiemethoden

Kies er één en de service start; open http://localhost:8765 in je browser.

### Methode A: handmatige installatie (start.sh)

De meest traditionele manier — ideaal als je elke stap wilt zien.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
./start.sh
```

Het script maakt automatisch een virtuele omgeving, installeert afhankelijkheden en opent de browser. Handmatig starten: python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python server.py

### Methode B: Docker-installatie

Geen Python- of ffmpeg-installatie nodig — één commando start de service; images worden gepubliceerd naar GHCR en Docker Hub (linux/amd64 en linux/arm64).

```bash
docker run -d -p 8765:8765 \
  -e AGNES_API_KEY=<jouw-sleutel> \
  -v ~/agnes-data/working:/app/.working_dir \
  -v ~/agnes-data/config:/app/.agnes_config \
  ghcr.io/lcy362/free-short-video:latest
```

Docker Hub-gebruikers: vervang de imagenaam door lcy362/free-short-video:latest. Mount altijd beide datamappen, anders gaan je video's en instellingen verloren bij het opnieuw aanmaken van de container. Vervang in PowerShell de \-regeleinden door backticks `.

### Methode C: npm-installatie (CLI)

Eén commando start de hele service — zonder klonen, zonder handmatige omgeving, ffmpeg automatisch meegeleverd.

```bash
npx free-short-video
# Of installeer globaal en voer uit: free-short-video (korte alias: fsv)
AGNES_API_KEY=<jouw-sleutel> npx free-short-video
```

Opties: --port <n> om de poort te wijzigen, --host 0.0.0.0 voor LAN-toegang, --no-open om het automatisch openen van de browser uit te schakelen. De eerste run maakt automatisch een virtuele omgeving en installeert afhankelijkheden.

### Methode D: installatie met AI-agent

Het project is ontworpen voor AI-programmeerassistenten — laat een agent de installatie doen.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
# Zeg dan tegen je AI-agent:
"Lees de AGENTS.md van dit project, installeer de afhankelijkheden, configureer de API-sleutel en start de service."
```

Het project bevat een AGENTS.md-installatiegids met een vierlaagse verificatiechecklist die de agent doorloopt en rapporteert.

## Zo controleer je de installatie

- De browser opent (of je bezoekt) http://localhost:8765 — de Agnes Video Generator-interface zien betekent succes
- Plak je gratis API-sleutel bovenaan de pagina en begin met genereren
- Tijdsindicatie: eenvoudige video ≈ 1–3 min, creatieve lange video (5 scènes) ≈ 10–20 min

## Gebruikstips

- Hervatten: na een onderbreking de service herstarten en op "Hervatten" klikken bij de onafgemaakte taak in de lijst
- Uitvoermap: alle bestanden staan in .working_dir/{timestamp}_{task_id}/; final_video.mp4 is de eindvideo (met vertelling en ondertitels)
- Poort bezet: als poort 8765 in gebruik is, voer dan lsof -ti:8765 | xargs kill uit op macOS/Linux; op Windows netstat -ano | findstr :8765 voor de PID en dan taskkill
- Er geldt een limiet van 16 API-aanroepen per minuut — die houdt de service gratis; het is niet dat je computer traag is

## Geen zin om te installeren?

Open de officiële website en probeer het gratis online — geen installatie nodig.

[Probeer het online →](https://video.lichuanyang.top)

## Official Resources

- Official page: https://video.lichuanyang.top/nl/guides/self-hosting
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top