> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fa)

# Leitfaden zum manuellen Modus

Pause an Generierungs-Checkpoints, um Artefakte zu prüfen oder zu verfeinern — Auto für Vibe, manuell für präzise Ausgabe.

Agnes Video Generator bietet jetzt einen manuellen Modus: Der Auto-Modus führt die gesamte Pipeline in einem Durchlauf aus — ideal für »gib eine Idee und generiere nach Vibe«. Der manuelle Modus pausiert an den gewählten Checkpoints, sodass Sie Zwischenartefakte bestätigen, ändern oder neu generieren können — ideal für Arbeiten mit klarem Ziel, und Sie können Artefakte an stärkere externe KI oder andere Tools übergeben, um das Ergebnis zu verbessern.

> 📖 **Official page:** [Leitfaden zum manuellen Modus](https://video.lichuanyang.top/de/guides/manual-mode)
> 🔗 **原文链接：** https://video.lichuanyang.top/de/guides/manual-mode

## Auto-Modus vs. manueller Modus

Beide Modi teilen sich dieselbe Pipeline — der Unterschied ist nur, ob Sie unterwegs anhalten:

### Auto-Modus — vibe video generating

Idee eingeben und die gesamte Pipeline läuft in einem Durchlauf: Storyboard → Referenzen → Videoclips → Vertonung → Untertitel → Finale, ohne Eingriff.

- Ideal für Vibe-Video-Generierung aus einer groben Idee
- Null manuelle Arbeit, ein Klick zum Ergebnis
- Ergebnisse mit etwas Zufall — gut zum Ausprobieren von Ideen

### Manueller Modus — precise output

Pause an Checkpoints, um jedes Artefakt zu bestätigen oder zu verfeinern. Storyboard anpassen, Vertonung polieren, Untertitel korrigieren, Clips verfeinern — oder Artefakte an stärkere externe KI bzw. Tools übergeben und das Ergebnis zurückführen.

- Ideal für klar definierte Ausgabeerwartungen
- Jede Stufe kann per Vorschau geprüft, geändert oder neu generiert werden
- Funktioniert mit stärkerer externer KI / ffmpeg / PIL

## Wo der manuelle Modus pausiert

Die Pausepunkte unterscheiden sich nach Aufgabentyp: Kreative Langvideos (creative) unterstützen feine Checkpoints — jede Stufe mit Artefakt kann pausieren; Manuskript, Gedicht, digitaler Sprecher und andere Typen nutzen die Standard-Checkpoints. Markieren Sie die gewünschten Punkte beim Erstellen der Aufgabe:

### Feine Checkpoints (Kreativ-Video)

- **Bildanalyse image_analysis** — Referenz- und Endbilder analysieren
- **Geschichte story** — Handlung generieren
- **Skript script** — Storyboard-Skript und Sprechertext generieren
- **Charakter-Referenz character_ref** — Charakter-Referenzbild generieren
- **Endbild-Prompts end_frame_prompts** — Endbild-Prompts für jede Szene generieren
- **Endbilder end_frame_gen** — Endbilder vorab generieren
- **Videoclips videos** — Videoclip jeder Szene ansehen und verfeinern
- **Vertonung audio** — Voice-over anhören; vor Neu-Synthese ggf. Text polieren
- **Untertitel subtitle** — Timing und Zeilenumbrüche prüfen
- **Finale final** — Endgültig zusammengesetztes Video bestätigen

### Standard-Checkpoints (Manuskript / Gedicht / Sprecher)

- **Storyboard scenes** — Drehbuch, Bildbeschreibungen und Sprechertext prüfen oder optimieren
- **Referenzen references** — Charakter-Referenzbild prüfen (Sprecher)
- **Videoclips videos** — Videoclip jeder Szene ansehen und verfeinern
- **Vertonung audio** — Voice-over anhören; vor Neu-Synthese ggf. Text polieren
- **Untertitel subtitle** — Timing und Zeilenumbrüche prüfen
- **Finale final** — Endgültig zusammengesetztes Video bestätigen

## Vier Wege, ein Artefakt zu bearbeiten

An einem Checkpoint können Sie einen der folgenden Wege wählen:

- **🤖 KI ändert für mich** — Änderungswunsch eingeben (z. B. »Szene 2 filmischer machen«), das Modell ändert direkt, Diff prüfen und anwenden.
- **✏️ Selbst bearbeiten** — Pfad des Artefakts kopieren, lokal bearbeiten (JSON / Untertitel / Bilder / Video), dann »geändert, weiter« klicken.
- **🤝 Externer Agent** — Kooperations-Prompt an einen stärkeren lokalen Agenten (z. B. TraeCode / CodeBuddy CLI) geben, Ergebnis zurückführen und weiter.
- **💻 Online-Editor** — Textartefakte (Skript / Vertonung / Untertitel) direkt im Editor bearbeiten, jederzeit mit dem Original vergleichen, speichern und fortfahren.

## Nur betroffene Schritte laufen neu

Nach einer Änderung läuft das System präzise über den Artefakt-Abhängigkeitsgraphen: Textänderung → nur Audio/Untertitel/Finale; Bildbeschreibungen → nur Referenzen/Videos/Finale. Nicht betroffene Artefakte bleiben erhalten.

## Jederzeit während des Laufs wechseln

Ein Auto-Task wechselt mit einem Klick zu manuell (Pause am nächsten sicheren Punkt); ein pausierter manueller Task wechselt zurück zu auto (Pausepunkte werden geleert und sofort zu Ende geführt).

## So wählen Sie: auto oder manuell?

Es gibt keine allein richtige Antwort — wählen Sie passend:

- Schnelle Ergebnisse & Ideen ausprobieren → Auto-Modus, Vibe-Generierung
- Klare Bild-/Stil-/Stimmerwartungen → manueller Modus, jedes Artefakt feinjustieren
- Ergebnis über dem Modell-Default → manueller Modus + stärkere externe KI oder Tools

## Standard-Pausepunkte

Beim Erstellen der Aufgabe werden die Pausepunkte automatisch nach Aufgabentyp vorbelegt (hinzufügbar/entfernbar; nicht markierte laufen automatisch durch):

- Kreativ-Video: Geschichte, Skript, Charakter-Referenz, Videoclips, Untertitel
- Manuskript / Gedicht: Storyboard, Videoclips, Untertitel
- Sprecher: Storyboard, Videoclips

## Wo der manuelle Modus nicht unterstützt wird

Einfaches (Einzelaufnahme) Text-zu-Video und einfache Bildtypen unterstützen keinen manuellen Modus (Artefakte werden nur nach Abschluss aufgelistet).

## Deine eigenen Skills wiederverwenden

Je mehr du im Manuellen Modus arbeitest, desto wiederkehrender sind Prompts, Skripte und Workflows. Bündle sie zu wiederverwendbaren Skills, damit dein Prozess und deine Gewohnheiten auf jeden AI-Agenten oder jedes Tool übertragbar sind.

Flint — ein lokaler, Open-Source AI-Skills-Manager desselben Autors — zentralisiert, taggt, entdoppelt und stellt deine Skills per Symlink/Kopie in beliebigen Agent- oder Projektverzeichnissen bereit. Deine Dateien, dein Eigentum — nie ausgesperrt.

- [Flint auf GitHub entdecken](https://github.com/lcy362/flint)

## Jetzt starten

Die Online-Demo nutzt den Auto-Modus; der manuelle Modus ist eine Desktop-Funktion — laden Sie sie herunter und wählen Sie bei der Aufgabenerstellung »Manuell«, um Checkpoint-Pausen zu erleben.

- [Online-Demo öffnen](https://video.lichuanyang.top/de/demo)
- [Desktop-Version herunterladen](https://github.com/lcy362/agnes-video-generator)

## Official Resources

- Official page: https://video.lichuanyang.top/de/guides/manual-mode
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top