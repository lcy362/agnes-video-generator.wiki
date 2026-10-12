> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Laat een AI-agent dit project bedienen

Van "de agent leest het project" tot "één skillset in elke agent" — drie niveaus

Dit project bevat een AGENTS.md die voor AI-codeerassistenten is geschreven: na dat ene document kan een agent het project installeren, video's maken en achterhalen waarom een run mislukte. De leereenheid overslaan? Installeer de skillset. Wissel je tussen agents? Er is een derde niveau.

> 📖 **Official page:** [Laat een AI-agent dit project bedienen](https://video.lichuanyang.top/nl/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/nl/guides/agent-skills

## Drie niveaus

### 1. Niveau 1: wijs je agent naar deze repository

De repository bevat AGENTS.md met de omgevingseisen, de vierlaagse deploymentchecklist en de gedeelde afspraken (logprefixen, retrymodel, i18n-regels). Clone hem en geef je agent de zin hieronder.

> Lees de AGENTS.md in dit project, installeer de afhankelijkheden, configureer de API-sleutel en start de server.

> Voer de deploymentcontroles uit.

Beperking: AGENTS.md staat in de repository, dus de agent moet erbij kunnen — en hij beschrijft zowel codewijzigingen als het bedienen van het project.

### 2. Niveau 2: installeer de skillset

De skillset bundelt het dagelijkse werk in drie kant-en-klare skills, zodat de agent het project niet eerst hoeft te doorgronden. Het zijn alleen documentatie en kleine scripts — geen servicecode, en er gaan geen sleutels doorheen.

**De drie skills**

- Gebruik: uitrollen, modus kiezen, een taak indienen en volgen, artefacten aanpassen bij checkpoints in handmatige modus
- Probleemoplossing: de echte oorzaak van een mislukte run vinden en of het de moeite waard is
- Bijdragen: de code wijzigen en de PR door de CI krijgen

**Aanbevolen: installeren met flint**

flint is een lokaal werkende open-source skillsmanager: houd je skills op één plek, registreer ze één keer en verspreid ze naar elke agent- of projectmap. Hij leest alleen lokale bronnen en kloont niets voor je — de bron die je registreert is de map die je hierboven kloonde. Open source en gratis, een ster is welkom.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory
```

**Of: handmatig kopiëren (zonder flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

Dezelfde skills zijn gewone mappen — kopieer ze naar .agents/skills/ van een project (elke agent die die map leest). De prijs: herhalen per project en per nieuwe agent.

**Vraag daarna om resultaten**

- Mijn taak is mislukt — zoek de oorzaak en zeg of het de moeite waard is die te verhelpen.
- De creatieve video kwam zonder geluid uit. Ik wil vertelling en ondertitels — stel het in en voer het uit.
- Neem mijn afgeronde taak, verbeter de storyboardprompts en regenereer alleen wat geraakt wordt.

- [Skills-repository](https://github.com/lcy362/agnes-video-generator-skills)
- [Volledige handleiding (repositorydocumentatie)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### 3. Niveau 3: één skillset, elke agent

Wissel je tussen agents, registreer de skills-repository dan één keer in flint, een lokaal werkende skillsmanager: hij symlinkt of kopieert de skills naar elke agent- en projectmap die je gebruikt. Alles draait lokaal — geen cloud, account of telemetrie.

- [Flint](https://github.com/lcy362/flint)

## Waar een agent het meest helpt: handmatige modus

Handmatige modus pauzeert de pipeline bij een checkpoint: de agent leest het artefactmanifest, bewerkt het bestand ter plaatse, toont welke vervolgstappen opnieuw lopen en bevestigt. "Vertelling bijschaven" wordt één verzoek.

- [Handleiding handmatige modus](https://video.lichuanyang.top/nl/guides/manual-mode)

## Hoe ze verschillen

- AGENTS.md — voor het wijzigen van de code van dit project
- De skillset — voor het bedienen van dit project
- Deze pagina — de gezaghebbende samenvatting waarnaar de site verwijst

## Begin nu

Een agent is niet verplicht: de web-Studio vereist geen installatie en de zelfgehoste versie kan het meest.

- [Zelf hosten](https://video.lichuanyang.top/nl/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/nl/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/nl/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top