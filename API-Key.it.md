> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# Ottieni una chiave API Agnes AI gratuita — Guida completa

Tutte le capacità IA di Agnes Video Generator sono alimentate dalla API Agnes gratuita. Registrati in 3 minuti, configura in tre modi, inizia a creare video IA a costo zero.

> 📖 **Official page:** [Ottieni una chiave API Agnes AI gratuita — Guida completa](https://video.lichuanyang.top/it/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/it/guides/api-key

## Come ottenere la chiave

1. **Apri la pagina di registrazione**

Vai su platform.agnes-ai.com e registrati con la tua email — completamente gratuito, senza carta di credito.
2. **Apri la gestione delle chiavi**

Dopo l'accesso, trova "API Key" o "Gestione chiavi" nella console.
3. **Crea e copia la tua chiave**

Clicca su crea, poi copia la tua chiave API — una lunga stringa di lettere e numeri. Conservala in un posto sicuro.
4. **Inizia a usarla gratis**

Incolla la chiave nell'interfaccia Web o impostala come variabile d'ambiente e inizia a generare video gratis, senza limiti. (massimo 16 chiamate API al minuto)

## Tre modi per configurarla

Scegline uno — i principianti iniziano con il metodo 1.

### Metodo 1: incollare nell'interfaccia Web (consigliato ai principianti)

Dopo l'avvio del servizio, apri http://localhost:8765, incolla la chiave nel campo in alto e salva — effetto immediato.


### Metodo 2: variabile d'ambiente AGNES_API_KEY

Ideale per Docker e deployment su server — la chiave non finisce mai nell'interfaccia.

```bash
export AGNES_API_KEY="your-api-key"
# Oppure prima del comando di avvio:
AGNES_API_KEY=your-api-key ./start.sh
```

### Metodo 3: configurare via API

Equivalente a compilare l'interfaccia Web — comodo per la configurazione scriptata.

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## Come verificare che la chiave funzioni

- Salva e inizia a generare — se la chiave è sbagliata, la generazione restituisce un errore 401.
- Non copiare spazi extra intorno alla chiave; uno spazio di troppo rompe l'autenticazione.

## Dove usare la chiave

- Demo online del sito ufficiale (senza installazione — incolla la chiave e vai)
- Agnes Video Generator installato localmente (vedi la guida all'auto-hosting)
- Studio Web (assembla le scene nel browser)
- Chiamate dirette all'API Agnes (vedi documentazione e guida alle chiamate)

## Fatto in 3 minuti — inizia a creare

Con la chiave in mano, il modo più rapido per provarlo è la demo online ufficiale — nessun software da installare.

[Apri la demo online →](https://video.lichuanyang.top/it/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/it/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top