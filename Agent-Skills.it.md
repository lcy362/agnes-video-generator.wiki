> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Lascia che un agente IA gestisca questo progetto

Installa una skill, poi descrivi semplicemente il risultato che vuoi

La skill è autonoma: installa il servizio, produce il video e individua gli errori da sola; questo progetto è solo il motore che guida. Non cloni questo repository e non memorizzi alcun comando.

> 📖 **Official page:** [Lascia che un agente IA gestisca questo progetto](https://video.lichuanyang.top/it/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/it/guides/agent-skills

## Cosa fa: un ciclo

- Installare: sondare l'ambiente, chiedere consenso, mettere il servizio in `~/.agnes-video`, avviarlo e verificarlo
- Creare: scegliere la pipeline, ricevere la chiave API in sicurezza, inviare il task e riportare l'avanzamento
- Consegnare: copiare il file nella cartella di output e riportare percorso, durata e risoluzione
- Diagnosticare: in caso di errore, raccogliere prove e classificare come configurazione, capacità upstream o difetto reale
- Correggere: dopo la tua approvazione, correggere un piccolo difetto, eseguire la pre-verifica e aprire una PR

## Installazione: due comandi

**Consigliato: installare con flint**

flint è un gestore di skill local-first e open source: registra questa skill una volta e distribuiscila in qualsiasi cartella di agente o progetto. Lavora solo su fonti locali e non clona mai per te, quindi la fonte da registrare è la cartella clonata sopra. Gratuito e aperto; una stella è gradita.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**L'agente installa il servizio da solo**

La skill installa e avvia il servizio su richiesta, quindi non serve clonare nulla in anticipo. Runtime, configurazione e video finali restano in un'unica radice dati, e le esecuzioni successive non installano nulla.

**Oppure: copiare a mano (senza flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

La stessa skill è una normale cartella: copiala in .agents/skills/ di un progetto (qualsiasi agente che legge quella cartella può usarla). Il costo: ripeterlo per ogni progetto e ogni nuovo agente.

## Dopo, chiedi risultati

- La mia attività è fallita — trova la causa e dimmi se vale la pena correggerla.
- Il video creativo è uscito senza audio. Voglio narrazione e sottotitoli — configuralo ed esegui.
- Prendi la mia attività completata, migliora i prompt dello storyboard e rigenera solo ciò che è interessato.

- [Repository delle competenze](https://github.com/lcy362/agnes-video-generator-skills)
- [Guida completa (documenti del repository)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## Dove l'agente aiuta di più: la modalità manuale

La modalità manuale mette in pausa la pipeline a un checkpoint: l'agente legge il manifest degli artefatti, modifica il file sul posto, mostra quali passi successivi verranno rieseguiti e approva. «Rifinisci la narrazione» diventa una sola richiesta.

- [Guida alla modalità manuale](https://video.lichuanyang.top/it/guides/manual-mode)

## Inizia ora

L'agente non è obbligatorio: lo Studio web non richiede installazione e la versione self-hosted è la più completa.

- [Guida al self-hosting](https://video.lichuanyang.top/it/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/it/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/it/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top