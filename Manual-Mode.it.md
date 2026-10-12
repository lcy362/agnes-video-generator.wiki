> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fa)

# Guida alla modalità manuale

Pausa ai punti di controllo per rivedere o rifinire gli artefatti — auto per la vibe, manuale per output preciso.

Agnes Video Generator ora offre una modalità manuale: la modalità automatica esegue l’intera pipeline in un colpo solo, ideale per «dammi un’idea e genera per vibe». La modalità manuale fa pausa ai punti di controllo scelti, lasciandoti confermare, modificare o rigenerare gli artefatti intermedi — ideale per lavori con un risultato chiaro, e puoi affidare gli artefatti a IA esterna più potente o ad altri strumenti per migliorare il risultato.

> 📖 **Official page:** [Guida alla modalità manuale](https://video.lichuanyang.top/it/guides/manual-mode)
> 🔗 **原文链接：** https://video.lichuanyang.top/it/guides/manual-mode

## Modalità automatica vs modalità manuale

Entrambe usano la stessa pipeline — l’unica differenza è se ti fermi a controllare lungo il percorso:

### Modalità automatica — vibe video generating

Inserisci un’idea e tutta la pipeline gira in un colpo solo: storyboard → riferimenti → clip → narrazione → sottotitoli → finale, senza intervento.

- Ideale per generare per vibe da un’idea (vibe video generating)
- Zero lavoro manuale, output con un clic
- Un po’ di casualità nei risultati — ottimo per esplorare idee

### Modalità manuale — precise output

Pausa ai punti di controllo per confermare o rifinire ogni artefatto. Regola lo storyboard, rifinisci la narrazione, correggi i sottotitoli, rifinisci le clip — oppure affida gli artefatti a IA esterna più potente e reintroduci il risultato.

- Ideale per aspettative di output chiaramente definite
- Ogni fase può essere visualizzata, modificata o rigenerata
- Funziona con IA esterna più potente / ffmpeg / PIL

## Dove la modalità manuale fa pausa

I punti di pausa variano per tipo di attività: i video lunghi creativi (creative) supportano punti di controllo fini — ogni fase che produce un artefatto può mettere in pausa; manoscritto, poesia, presentatore e altri tipi usano i punti standard. Spunta i punti desiderati alla creazione dell’attività:

### Punti di controllo fini (Video creativo)

- **Analisi immagine image_analysis** — Analizzare riferimenti e immagini finali
- **Storia story** — Generare la trama
- **Sceneggiatura script** — Generare lo storyboard e il testo della narrazione
- **Riferimento personaggio character_ref** — Generare l’immagine di riferimento del personaggio
- **Prompt immagini finali end_frame_prompts** — Generare prompt delle immagini finali per ogni scena
- **Immagini finali end_frame_gen** — Pre-generare le immagini finali
- **Clip videos** — Anteprima e rifinitura della clip di ogni scena
- **Narrazione audio** — Ascoltare la voce fuori campo; rifinire il testo prima di risintetizzare se serve
- **Sottotitoli subtitle** — Controllare tempi e interruzioni di riga
- **Finale final** — Confermare il video finale montato

### Punti di controllo standard (Manoscritto / Poesia / Presentatore)

- **Storyboard scenes** — Rivedere o ottimizzare la sceneggiatura, le descrizioni visive e il testo della narrazione
- **Riferimenti references** — Controllare l’immagine di riferimento del personaggio (presentatore)
- **Clip videos** — Anteprima e rifinitura della clip di ogni scena
- **Narrazione audio** — Ascoltare la voce fuori campo; rifinire il testo prima di risintetizzare se serve
- **Sottotitoli subtitle** — Controllare tempi e interruzioni di riga
- **Finale final** — Confermare il video finale montato

## Quattro modi per trattare un artefatto

In pausa, scegli un modo per trattare l’artefatto corrente:

- **🤖 L’IA modifica per me** — Scrivi una richiesta (es. «rendere la scena 2 più cinematografica»), il modello modifica, rivedi il diff e applica.
- **✏️ Modifico io** — Copia il percorso dell’artefatto, modificalo localmente (JSON / sottotitoli / immagini / video) e clicca «modificato, continua».
- **🤝 Agente esterno** — Copia il prompt di collaborazione a un agente locale più potente (es. TraeCode / CodeBuddy CLI), reintroduci il risultato e continua.
- **💻 Editor online** — Modifica gli artefatti testuali (sceneggiatura / narrazione / sottotitoli) direttamente nell’editor, confronta con l’originale in qualsiasi momento, salva e continua.

## Solo i passaggi interessati vengono rieseguiti

Dopo una modifica, il sistema riesegue con precisione tramite il grafo delle dipendenze: cambiare la narrazione → solo audio/sottotitoli/finale; cambiare le descrizioni visive → solo riferimenti/video/finale. Gli artefatti non interessati restano invariati.

## Passa da una modalità all’altra in qualsiasi momento

Un’attività automatica passa a manuale in un clic (pausa al prossimo punto sicuro); un’attività manuale in pausa torna automatica (svuota i punti di pausa e termina subito).

## Come scegliere: automatica o manuale?

Non esiste una sola risposta — scegli ciò che si adatta:

- Output rapido ed esplorazione di idee → modalità automatica, generazione per vibe
- Aspettative chiare su immagine / stile / voce → modalità manuale, regolazione fine di ogni artefatto
- Risultato oltre il default del modello → modalità manuale + IA esterna più potente o strumenti

## Punti di pausa predefiniti

I punti di pausa predefiniti vengono precompilati automaticamente in base al tipo di attività alla creazione (aggiungibili/rimovibili; i non spuntati passano automaticamente):

- Video creativo: storia, sceneggiatura, riferimento personaggio, clip, sottotitoli
- Manoscritto / Poesia: storyboard, clip, sottotitoli
- Presentatore: storyboard, clip

## Dove la modalità manuale non è supportata

I tipi testo-a-video semplice (ripresa singola) e immagine semplice non supportano la modalità manuale (gli artefatti sono elencati solo dopo il completamento).

## Riutilizza i tuoi Skills

Più lavori in modalità manuale, più i tuoi prompt, script e flussi si ripetono. Racchiudili in Skills riutilizzabili affinché il tuo processo e le tue abitudini si applichino a qualsiasi agente o strumento AI.

Flint — un gestore di Skills AI open source, local-first, dello stesso autore — centralizza, etichetta, deduplica e distribuisce i tuoi Skills in qualsiasi directory di agente o progetto tramite symlink/copia. I tuoi file, i tuoi asset — mai bloccati.

- [Scopri Flint su GitHub](https://github.com/lcy362/flint)

## Inizia a creare

La demo online usa la modalità automatica; quella manuale è una funzionalità desktop — scaricala e scegli «Manuale» alla creazione di un’attività per vivere le pause di controllo.

- [Apri la demo online](https://video.lichuanyang.top/it/demo)
- [Scarica la versione desktop](https://github.com/lcy362/agnes-video-generator)

## Official Resources

- Official page: https://video.lichuanyang.top/it/guides/manual-mode
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top