> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Laat een AI-agent dit project bedienen

Installeer één skill en beschrijf daarna gewoon het gewenste resultaat

De skill staat op zichzelf: hij installeert de dienst, maakt de video en zoekt zelf uit waar een run op stukliep; dit project is alleen de engine die hij aanstuurt. Je clonet deze repository niet en leert geen enkel commando uit je hoofd.

> 📖 **Official page:** [Laat een AI-agent dit project bedienen](https://video.lichuanyang.top/nl/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/nl/guides/agent-skills

## Wat hij doet: één lus

- Installeren: omgeving peilen, toestemming vragen, de dienst in `~/.agnes-video` zetten, starten en verifiëren
- Maken: pipeline kiezen, de API-sleutel veilig ontvangen, de taak indienen en voortgang melden
- Leveren: het bestand naar de uitvoermap kopiëren en pad, duur en resolutie melden
- Diagnosticeren: bij een fout bewijs verzamelen en indelen als configuratie, upstream-capaciteit of een echt defect
- Herstellen: na jouw akkoord een klein defect verhelpen, de pre-check draaien en een PR openen

## Installatie: twee commando’s

**Aanbevolen: installeren met flint**

flint is een local-first, opensource skillsmanager: registreer deze skill één keer en verspreid hem naar elke agent- of projectmap. Hij werkt alleen met lokale bronnen en clonet nooit voor je — de bron die je registreert is dus de map die je hierboven hebt gecloned. Gratis en open source; een ster is welkom.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**De agent installeert de dienst zelf**

De skill installeert en start de dienst op verzoek, dus er hoeft niets vooraf gecloned te worden. Runtime, configuratie en afgewerkte video's staan in één dataroot, en latere runs installeren niets.

**Of: handmatig kopiëren (zonder flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

Dezelfde skill is gewoon een map: kopieer hem naar .agents/skills/ van een project (elke agent die die map leest kan hem gebruiken). De prijs: herhalen per project en per nieuwe agent.

## Vraag daarna om resultaten

- Mijn taak is mislukt — zoek de oorzaak en zeg of het de moeite waard is die te verhelpen.
- De creatieve video kwam zonder geluid uit. Ik wil vertelling en ondertitels — stel het in en voer het uit.
- Neem mijn afgeronde taak, verbeter de storyboardprompts en regenereer alleen wat geraakt wordt.

- [Skills-repository](https://github.com/lcy362/agnes-video-generator-skills)
- [Volledige handleiding (repositorydocumentatie)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## Waar een agent het meest helpt: handmatige modus

Handmatige modus pauzeert de pipeline bij een checkpoint: de agent leest het artefactmanifest, bewerkt het bestand ter plaatse, toont welke vervolgstappen opnieuw lopen en bevestigt. "Vertelling bijschaven" wordt één verzoek.

- [Handleiding handmatige modus](https://video.lichuanyang.top/nl/guides/manual-mode)

## Begin nu

Een agent is niet verplicht: de web-Studio vereist geen installatie en de zelfgehoste versie kan het meest.

- [Zelf hosten](https://video.lichuanyang.top/nl/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/nl/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/nl/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top