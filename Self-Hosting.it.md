> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fa)

# Guida all'auto-hosting — 4 modi gratuiti per eseguire il generatore video IA

Esegui Agnes Video Generator sul tuo computer o server: manuale, Docker, npm o agente IA — scegline una, completamente gratuito, senza GPU.

> 📖 **Official page:** [Guida all'auto-hosting — 4 modi gratuiti per eseguire il generatore video IA](https://video.lichuanyang.top/it/guides/self-hosting)
> 🔗 **原文链接：** https://video.lichuanyang.top/it/guides/self-hosting

## Requisiti di sistema

Verifica questi requisiti prima del deployment (puoi saltarli con Docker — l'immagine include tutte le dipendenze):

- Python 3.10+ (necessario per i metodi manuale e npm)
- ffmpeg (solo metodo manuale; Docker e npm lo includono)
- Node.js 18+ (solo metodo npm)
- Git (per clonare il repository)
- Niente GPU, niente grande memoria — tutti i calcoli IA avvengono nel cloud, un normale portatile è sufficiente

## Quattro metodi di deployment

Scegline uno e il servizio parte; apri http://localhost:8765 nel browser.

### Metodo A: deployment manuale (start.sh)

Il modo più tradizionale — ideale se vuoi vedere ogni passaggio.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
./start.sh
```

Lo script crea automaticamente un ambiente virtuale, installa le dipendenze e apre il browser. Avvio manuale: python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python server.py

### Metodo B: deployment Docker

Nessuna installazione di Python o ffmpeg — un comando avvia il servizio; le immagini sono pubblicate su GHCR e Docker Hub (linux/amd64 e linux/arm64).

```bash
docker run -d -p 8765:8765 \
  -e AGNES_API_KEY=<tua-chiave> \
  -v ~/agnes-data/working:/app/.working_dir \
  -v ~/agnes-data/config:/app/.agnes_config \
  ghcr.io/lcy362/free-short-video:latest
```

Utenti Docker Hub: sostituisci il nome dell'immagine con lcy362/free-short-video:latest. Monta sempre entrambe le directory dati, altrimenti video e impostazioni andranno persi alla ricreazione del container. In PowerShell sostituisci le \ di fine riga con i backtick `.

### Metodo C: deployment npm (CLI)

Un comando avvia l'intero servizio — senza clonare, senza configurare l'ambiente, ffmpeg incluso automaticamente.

```bash
npx free-short-video
# Oppure installa globalmente ed esegui: free-short-video (alias breve: fsv)
AGNES_API_KEY=<tua-chiave> npx free-short-video
```

Opzioni: --port <n> per cambiare porta, --host 0.0.0.0 per l'accesso dalla LAN, --no-open per non aprire automaticamente il browser. Il primo avvio crea l'ambiente virtuale e installa le dipendenze automaticamente.

### Metodo D: deployment assistito da agente IA

Il progetto è pensato per gli assistenti di programmazione IA — lascia che un agente gestisca il deployment.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
# Poi di' al tuo agente IA:
"Leggi il AGENTS.md di questo progetto, installa le dipendenze, configura la chiave API e avvia il servizio."
```

Il progetto include una guida al deployment AGENTS.md con una checklist di verifica a quattro livelli che l'agente esegue e riporta.

## Come verificare il deployment

- Il browser si apre (o visiti) http://localhost:8765 — vedere l'interfaccia di Agnes Video Generator significa successo
- Incolla la tua chiave API gratuita in alto nella pagina e inizia a generare
- Riferimenti di tempo: video semplice ≈ 1–3 min, video lungo creativo (5 scene) ≈ 10–20 min

## Consigli d'uso

- Riprendi: dopo un'interruzione, riavvia il servizio e clicca su "Riprendi" sull'attività incompleta nell'elenco
- Directory di output: tutti i file sono in .working_dir/{timestamp}_{task_id}/; final_video.mp4 è il video finale (con narrazione e sottotitoli)
- Porta occupata: se la porta 8765 è in uso, esegui lsof -ti:8765 | xargs kill su macOS/Linux; su Windows usa netstat -ano | findstr :8765 per trovare il PID e poi taskkill
- C'è un limite di 16 chiamate API al minuto — esiste per mantenere il servizio gratuito; non è che il tuo computer sia lento

## Non vuoi installare?

Apri il sito ufficiale e provalo online gratuitamente — nessuna installazione necessaria.

[Provalo online →](https://video.lichuanyang.top)

## Official Resources

- Official page: https://video.lichuanyang.top/it/guides/self-hosting
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top