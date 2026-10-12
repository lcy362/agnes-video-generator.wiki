> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Lascia che un agente IA gestisca questo progetto

Da «l'agente legge il progetto» a «un set di competenze in ogni agente» — tre livelli

Questo progetto include un AGENTS.md scritto per assistenti di coding IA: con quel solo documento un agente installa il progetto, produce video e scopre perché un'esecuzione è fallita. Vuoi saltare il passo «impara prima»? Installa il set di competenze. Alterni più agenti? Esiste un terzo livello.

> 📖 **Official page:** [Lascia che un agente IA gestisca questo progetto](https://video.lichuanyang.top/it/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/it/guides/agent-skills

## Tre livelli

### 1. Livello 1: indirizza l'agente a questo repository

Il repository include AGENTS.md con i requisiti d'ambiente, la checklist di distribuzione a quattro livelli e le convenzioni condivise (prefissi di log, modello di retry, regole i18n). Clonalo e passa la frase qui sotto al tuo agente.

> Leggi l'AGENTS.md di questo progetto, installa le dipendenze, configura la chiave API e avvia il server.

> Esegui i controlli di distribuzione.

Limite: AGENTS.md vive nel repository, quindi l'agente deve poterlo leggere — e copre sia la modifica del codice sia la gestione del progetto.

### 2. Livello 2: installa il set di competenze

Il set raccoglie le operazioni quotidiane in tre competenze pronte, così l'agente non deve prima studiare il progetto. Sono solo documentazione e piccoli script — nessun codice del servizio e nessuna chiave vi transita.

**Le tre competenze**

- Uso: distribuire, scegliere la modalità, inviare e seguire un'attività, modificare gli artefatti ai checkpoint della modalità manuale
- Diagnostica: trovare la causa reale di un fallimento e se vale la pena correggerla
- Contributo: modificare il codice e far passare la PR nella CI

**Consigliato: installare con flint**

flint è un gestore di competenze local-first e open source: tieni le competenze in un unico posto, registrale una volta e distribuiscile in qualsiasi cartella di agente o progetto. Legge solo sorgenti locali e non clona mai al posto tuo: la sorgente da registrare è la cartella clonata sopra. Libero e gratuito, una stella è gradita.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory
```

**Oppure: copiare a mano (senza flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

Le stesse competenze sono semplici cartelle: copiale in .agents/skills/ di un progetto (qualsiasi agente che legga quella cartella). Il prezzo: ripetere per ogni progetto e per ogni nuovo agente.

**Dopo, chiedi risultati**

- La mia attività è fallita — trova la causa e dimmi se vale la pena correggerla.
- Il video creativo è uscito senza audio. Voglio narrazione e sottotitoli — configuralo ed esegui.
- Prendi la mia attività completata, migliora i prompt dello storyboard e rigenera solo ciò che è interessato.

- [Repository delle competenze](https://github.com/lcy362/agnes-video-generator-skills)
- [Guida completa (documenti del repository)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### 3. Livello 3: un set di competenze, tutti gli agenti

Se alterni più agenti, registra il repository delle competenze una volta in flint, un gestore di competenze locale: collega o copia le competenze in ogni cartella di agente e progetto che usi. Tutto gira in locale — senza cloud, account o telemetria.

- [Flint](https://github.com/lcy362/flint)

## Dove l'agente aiuta di più: la modalità manuale

La modalità manuale mette in pausa la pipeline a un checkpoint: l'agente legge il manifest degli artefatti, modifica il file sul posto, mostra quali passi successivi verranno rieseguiti e approva. «Rifinisci la narrazione» diventa una sola richiesta.

- [Guida alla modalità manuale](https://video.lichuanyang.top/it/guides/manual-mode)

## Differenze

- AGENTS.md — per modificare il codice di questo progetto
- Il set di competenze — per gestire questo progetto
- Questa pagina — il riepilogo autorevole citato dal sito

## Inizia ora

L'agente non è obbligatorio: lo Studio web non richiede installazione e la versione self-hosted è la più completa.

- [Guida al self-hosting](https://video.lichuanyang.top/it/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/it/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/it/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top