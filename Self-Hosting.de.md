> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fa)

# Self-Hosting-Anleitung — 4 Wege, den KI-Videogenerator kostenlos zu betreiben

Betreiben Sie Agnes Video Generator auf Ihrem eigenen Computer oder Server: manuell, per Docker, npm oder KI-Agent — wählen Sie eine Variante, komplett kostenlos, ohne GPU.

> 📖 **Official page:** [Self-Hosting-Anleitung — 4 Wege, den KI-Videogenerator kostenlos zu betreiben](https://video.lichuanyang.top/de/guides/self-hosting)
> 🔗 **原文链接：** https://video.lichuanyang.top/de/guides/self-hosting

## Systemvoraussetzungen

Prüfen Sie vor der Bereitstellung folgende Voraussetzungen (bei Docker überspringbar — das Image enthält bereits alle Abhängigkeiten):

- Python 3.10+ (erforderlich für manuelle und npm-Methode)
- ffmpeg (nur für die manuelle Methode; Docker und npm bringen es mit)
- Node.js 18+ (nur für die npm-Methode)
- Git (zum Klonen des Repositorys)
- Keine GPU, kein großer Arbeitsspeicher nötig — alle KI-Berechnungen laufen in der Cloud, ein normaler Laptop genügt

## Vier Bereitstellungsmethoden

Wählen Sie eine beliebige Methode; der Dienst startet und ist unter http://localhost:8765 erreichbar.

### Methode A: Manuelle Bereitstellung (start.sh)

Die traditionellste Methode — ideal, wenn Sie jeden Schritt verstehen möchten.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
./start.sh
```

Das Skript erstellt automatisch eine virtuelle Umgebung, installiert Abhängigkeiten und öffnet den Browser. Manueller Start: python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python server.py

### Methode B: Docker-Bereitstellung

Keine Installation von Python oder ffmpeg nötig — ein Befehl startet den Dienst; Images werden für GHCR und Docker Hub (linux/amd64 & linux/arm64) veröffentlicht.

```bash
docker run -d -p 8765:8765 \
  -e AGNES_API_KEY=<ihr-api-key> \
  -v ~/agnes-data/working:/app/.working_dir \
  -v ~/agnes-data/config:/app/.agnes_config \
  ghcr.io/lcy362/free-short-video:latest
```

Docker-Hub-Nutzer ersetzen den Image-Namen durch lcy362/free-short-video:latest. Hängen Sie unbedingt beide Datenverzeichnisse ein, sonst gehen Videos und Einstellungen beim Neuerstellen des Containers verloren. In PowerShell ersetzen Sie \ durch Backticks `.

### Methode C: npm-Bereitstellung (CLI)

Ein Befehl startet den gesamten Dienst — ohne Klonen, ohne manuelle Umgebung, ffmpeg automatisch enthalten.

```bash
npx free-short-video
# Oder global installieren und ausführen: free-short-video (kurzer Alias: fsv)
AGNES_API_KEY=<ihr-api-key> npx free-short-video
```

Optionen: --port <n> für einen anderen Port, --host 0.0.0.0 für LAN-Zugriff, --no-open zum Deaktivieren des automatischen Browser-Öffnens. Beim ersten Start werden automatisch eine virtuelle Umgebung und Abhängigkeiten eingerichtet.

### Methode D: Bereitstellung mit KI-Agent

Das Projekt ist für KI-Programmierassistenten konzipiert — der Agent übernimmt die Bereitstellung.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
# Sagen Sie dann Ihrem KI-Agenten:
"Lesen Sie die AGENTS.md dieses Projekts, installieren Sie die Abhängigkeiten, konfigurieren Sie den API-Key und starten Sie den Dienst."
```

Das Projekt enthält eine AGENTS.md-Bereitstellungsanleitung mit einer vierstufigen Verifikations-Checkliste, die der Agent durchläuft und meldet.

## Erfolgreiche Bereitstellung erkennen

- Der Browser öffnet (oder Sie besuchen) http://localhost:8765 — die Agnes-Video-Generator-Oberfläche bedeutet Erfolg
- Fügen Sie oben auf der Seite Ihren kostenlosen API-Key ein und starten Sie die Generierung
- Zeitrichtwerte: einfaches Video ≈ 1–3 Min., kreatives Langvideo (5 Szenen) ≈ 10–20 Min.

## Nutzungstipps

- Fortsetzen: Nach einer Unterbrechung den Dienst neu starten und in der Aufgabenliste auf „Fortsetzen“ klicken
- Ausgabeverzeichnis: Alle Artefakte liegen unter .working_dir/{Zeitstempel}_{task_id}/; final_video.mp4 ist das Endvideo (mit Erzählung und Untertiteln)
- Port belegt: Bei Port 8765 unter macOS/Linux lsof -ti:8765 | xargs kill ausführen; unter Windows netstat -ano | findstr :8765 für die PID, dann taskkill
- Es gilt ein API-Limit von 16 Aufrufen pro Minute — das hält den Dienst kostenlos; Ihre Hardware ist nicht langsam

## Keine Installation nötig?

Öffnen Sie die offizielle Website und testen Sie online kostenlos — ganz ohne Installation.

[Jetzt online testen →](https://video.lichuanyang.top)

## Official Resources

- Official page: https://video.lichuanyang.top/de/guides/self-hosting
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top