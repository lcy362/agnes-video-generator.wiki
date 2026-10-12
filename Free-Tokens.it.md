> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fa)

# Token gratuiti: due modi per ottenere API di modelli di testo senza spendere

Collega i modelli gratuiti di AMD Radeon Cloud e OpenRouter al provider di testo di Agnes Video Generator e usa sceneggiatura IA e prompt a costo zero

Dalla v7.0.0 il livello di generazione del testo di Agnes Video Generator accetta provider di terze parti. Sceneggiatura IA, prompt di scena, suddivisione di poesie, segmentazione di manoscritti e riscrittura dei prompt delle immagini non devono più girare sul modello Agnes integrato: possono girare su un modello gratuito che configuri tu. Due opzioni valgono la pena adesso: l’API di modelli gratuita Radeon Cloud di AMD e i modelli gratuiti di OpenRouter il cui ID termina con `:free`.

> 📖 **Official page:** [Token gratuiti: due modi per ottenere API di modelli di testo senza spendere](https://video.lichuanyang.top/it/guides/free-tokens)
> 🔗 **原文链接：** https://video.lichuanyang.top/it/guides/free-tokens

## Due opzioni gratuite

### AMD Radeon Cloud — API di modelli gratuita ufficiale di AMD

Per i modelli di testo consigliamo ora AMD Radeon Cloud — l’API di modelli gratuita ufficiale di AMD. Sono supportati anche i modelli gratuiti di altri fornitori (quelli a pagamento funzionano pure, ma non servono).

- Come ottenere una chiave: accedi a Token Factory e apri Public Free Model APIs (basta telefono, email o accesso con GitHub — nessuna carta richiesta).
- Scegli il protocollo compatibile OpenAI e usa la Base URL qui sotto.
- L’endpoint condiviso gratuito offre diversi modelli comuni (ad es. DeepSeek-V4-Flash, Qwen3.8-Flash-Next, MiniCPM5-1B); una sola chiave vale per tutti: controlla l’elenco reale sulla pagina.
- Nota: l’endpoint condiviso è limitato per chiave e per IP e ha un tetto giornaliero; va bene per debug e attività di testo leggere, non come API di produzione ad alta concorrenza.

**Base URL (protocollo compatibile OpenAI)**: `https://developer.amd.com.cn/radeon/api/v1`

- [Ottieni una chiave su Token Factory](https://developer.amd.com.cn/radeon/modelapis)

### OpenRouter — Gateway di aggregazione di modelli gratuiti

OpenRouter riunisce i modelli di molti fornitori dietro un unico endpoint compatibile OpenAI, e molti hanno una variante gratuita: se l’ID del modello termina con `:free` puoi chiamarlo gratis, e una sola chiave vale per tutti i modelli. Comodo quando vuoi più modelli insieme o confrontare il loro stile di scrittura.

- Come ottenere una chiave: registrati su OpenRouter (basta l’accesso con Google o GitHub), poi crea una chiave API nella pagina Keys — nessuna carta richiesta.
- Esempi di modelli gratuiti: `z-ai/glm-5.2:free`, `qwen/qwen3.8-27b:free`, `google/gemma-4-31b-it:free`, `nvidia/nemotron-3-super-120b-a12b:free` e altri; l’elenco cambia nel tempo, quindi controlla l’elenco ufficiale dei modelli gratuiti.
- Limiti: le varianti gratuite hanno tetti per minuto e per giorno, graduati in base ai crediti acquistati storicamente dall’account, e account o chiavi aggiuntivi non li aggirano; anche il provider a monte può restituire 429, e in quel caso basta riprovare.
- Come si usa: il protocollo è di nuovo compatibile OpenAI, la Base URL è qui sotto, e basta inserire l’id del modello (con suffisso `:free`) nell’elenco modelli del provider.

**Base URL (protocollo compatibile OpenAI)**: `https://openrouter.ai/api/v1`

- [Crea una chiave su OpenRouter](https://openrouter.ai/keys)

## Collegamento nella versione self-hosted

1. 1. Procurati una chiave gratuita su AMD o OpenRouter.
2. 2. Esegui la versione self-hosted 7.0.0 o successiva (il Web Studio usa ancora il modello di testo Agnes integrato e non ha ancora aperto i provider di terze parti).
3. 3. Apri l’interfaccia web locale (predefinita http://localhost:8765), vai in Gestione provider nelle impostazioni e clicca Aggiungi provider.
4. 4. Scegli il protocollo compatibile OpenAI, incolla la Base URL corrispondente e la tua chiave, usa Recupera o digita un id modello; salva e passa il modello di testo a quello di quel provider.

## Da tenere a mente

- Questa possibilità per ora esiste solo nella versione self-hosted (v7.0.0 e successive): il Web Studio continua a usare il modello di testo Agnes integrato e arriverà più avanti.
- Le quote gratuite sono limitate e possono cambiare in qualsiasi momento: prova prima un’attività piccola, poi decidi se affidarti ogni giorno.
- Le chiavi restano nella tua istanza self-hosted (o nel browser) e non vengono inviate a questo sito — ma non condividere una chiave pubblicamente.
- I modelli immagine e video non hanno ancora un’alternativa gratuita adeguata, quindi non sono configurabili; se ne conosci uno valido, apri una Issue o una Discussion su GitHub.

## Inizia a creare

Una volta configurato il modello di testo gratuito, sceneggiatura IA, prompt di scena e prompt immagine passano dal tuo provider, e la generazione video resta gratuita.

- [Apri lo Studio web](https://video.lichuanyang.top/it/studio)
- [Guida al self-hosting](https://video.lichuanyang.top/it/guides/self-hosting)

## Official Resources

- Official page: https://video.lichuanyang.top/it/guides/free-tokens
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top