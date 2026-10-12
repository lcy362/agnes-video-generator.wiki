> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fa)

# Handleiding handmatige modus

Pauzeer bij generatiecontrolepunten om artefacten te controleren of verfijnen — auto voor vibe, handmatig voor nauwkeurige output.

Agnes Video Generator biedt nu een handmatige modus: de automatische modus draait de hele pipeline in één keer, ideaal voor «geef een idee en genereer op vibe». De handmatige modus pauzeert bij de gekozen controlepunten, zodat je tussenartefacten kunt bevestigen, wijzigen of opnieuw genereren — ideaal voor werk met een duidelijk doel, en je kunt artefacten aan sterkere externe AI of andere tools geven om het resultaat te verbeteren.

> 📖 **Official page:** [Handleiding handmatige modus](https://video.lichuanyang.top/nl/guides/manual-mode)
> 🔗 **原文链接：** https://video.lichuanyang.top/nl/guides/manual-mode

## Automatische modus vs handmatige modus

Beide modi gebruiken dezelfde pipeline — het verschil is alleen of je onderweg stopt om te controleren:

### Automatische modus — vibe video generating

Voer een idee in en de hele pipeline draait in één keer: storyboard → referenties → clips → voice-over → ondertitels → finale, zonder tussenkomst.

- Ideaal voor vibe-videogeneratie vanuit een idee (vibe video generating)
- Geen handmatig werk, output met één klik
- Enige willekeur in resultaten — goed om ideeën te verkennen

### Handmatige modus — precise output

Pauzeer bij controlepunten om elk artefact te bevestigen of verfijnen. Pas het storyboard aan, polijst de voice-over, corrigeer ondertitels, verfijn clips — of geef artefacten aan sterkere externe AI en voer het resultaat terug.

- Ideaal voor duidelijk gedefinieerde outputverwachtingen
- Elke fase kan worden voorvertoond, gewijzigd of opnieuw gegenereerd
- Werkt met sterkere externe AI / ffmpeg / PIL

## Waar de handmatige modus pauzeert

Pauzepunten verschillen per taaktype: creatieve lange video’s (creative) ondersteunen fijne controlepunten — elke fase met een artefact kan pauzeren; manuscript, gedicht, presentator en andere typen gebruiken de standaardpunten. Vink de gewenste punten aan bij het maken van de taak:

### Fijne controlepunten (Creatieve video)

- **Beeldanalyse image_analysis** — Referenties en eindbeelden analyseren
- **Verhaal story** — Plot genereren
- **Script script** — Storyboardscript en voice-overtekst genereren
- **Karakterreferentie character_ref** — Karakterreferentiebeeld genereren
- **Eindbeeldprompts end_frame_prompts** — Eindbeeldprompts voor elke scène genereren
- **Eindbeelden end_frame_gen** — Eindbeelden vooraf genereren
- **Clips videos** — Videoclip van elke scène voorvertonen en verfijnen
- **Voice-over audio** — Voice-over beluisteren; tekst eventueel polijsten vóór hersynthese
- **Ondertitels subtitle** — Timing en regeleinden controleren
- **Finale final** — Uiteindelijke gemonteerde video bevestigen

### Standaard controlepunten (Manuscript / Gedicht / Presentator)

- **Storyboard scenes** — Script, visuele beschrijvingen en voice-overtekst controleren of optimaliseren
- **Referenties references** — Karakterreferentiebeeld controleren (presentator)
- **Clips videos** — Videoclip van elke scène voorvertonen en verfijnen
- **Voice-over audio** — Voice-over beluisteren; tekst eventueel polijsten vóór hersynthese
- **Ondertitels subtitle** — Timing en regeleinden controleren
- **Finale final** — Uiteindelijke gemonteerde video bevestigen

## Vier manieren om een artefact te behandelen

Kies bij een pauze een manier om het huidige artefact te behandelen:

- **🤖 AI wijzigt voor mij** — Typ een wijzigingsverzoek (bijv. «scène 2 filmischer maken»), het model wijzigt, bekijk de diff en pas toe.
- **✏️ Zelf bewerken** — Kopieer het pad van het artefact, bewerk lokaal (JSON / ondertitels / afbeeldingen / video) en klik op «gewijzigd, doorgaan».
- **🤝 Externe agent** — Kopieer de samenwerkingsprompt naar een sterkere lokale agent (bijv. TraeCode / CodeBuddy CLI), voer het resultaat terug en ga door.
- **💻 Online-editor** — Bewerk tekstartefacten (script / voice-over / ondertitels) direct in de editor, vergelijk op elk moment met het origineel, sla op en ga door.

## Alleen getroffen stappen worden opnieuw uitgevoerd

Na een wijziging voert het systeem precies opnieuw uit via de artefact-afhankelijkheidsgrafiek: tekst wijzigen → alleen audio/ondertitels/finale; visuele beschrijvingen wijzigen → alleen referenties/video/finale. Niet-getroffen artefacten blijven behouden.

## Wissel op elk moment tijdens het draaien

Een automatische taak schakelt met één klik naar handmatig (pauze bij het volgende veilige punt); een gepauzeerde handmatige taak schakelt terug naar automatisch (wist pauzepunten en loopt meteen af).

## Hoe kies je: automatisch of handmatig?

Er is geen enkel juist antwoord — kies wat past:

- Snelle output & ideeën verkennen → automatische modus, vibe-generatie
- Duidelijke beeld-/stijl-/stemverwachtingen → handmatige modus, elk artefact fijnregelen
- Resultaat boven de standaard van het model → handmatige modus + sterkere externe AI of tools

## Standaard pauzepunten

De standaard pauzepunten worden automatisch vooraf ingevuld op basis van het taaktype bij het maken (toe te voegen/verwijderen; niet aangevinkte passeren automatisch):

- Creatieve video: verhaal, script, karakterreferentie, clips, ondertitels
- Manuscript / Gedicht: storyboard, clips, ondertitels
- Presentator: storyboard, clips

## Waar de handmatige modus niet wordt ondersteund

Eenvoudige (enkele opname) tekst-naar-video en eenvoudige beeldtypen ondersteunen geen handmatige modus (artefacten worden alleen na voltooiing vermeld).

## Hergebruik je eigen Skills

Hoe meer je in handmatige modus werkt, hoe vaker prompts, scripts en workflows zich herhalen. Bundel ze in herbruikbare Skills zodat je proces en gewoonten meegaan naar elke AI-agent of elk hulpmiddel.

Flint — een lokaal-first, open-source AI-vaardighedenbeheerder van dezelfde auteur — centreert, tagt, ontdubbel en levert je Skills via symlink/kopie in elke agent- of projectmap. Jouw bestanden, jouw assets — nooit opgesloten.

- [Ontdek Flint op GitHub](https://github.com/lcy362/flint)

## Begin met creëren

De online demo gebruikt de automatische modus; de handmatige modus is een desktopfunctie — download en kies «Handmatig» bij het maken van een taak om controlepunten-pauzes te ervaren.

- [Open online demo](https://video.lichuanyang.top/nl/demo)
- [Desktopversie downloaden](https://github.com/lcy362/agnes-video-generator)

## Official Resources

- Official page: https://video.lichuanyang.top/nl/guides/manual-mode
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top