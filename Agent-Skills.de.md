> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Ein KI-Agent bedient dieses Projekt

Von „der Agent liest das Projekt" bis „ein Skill-Set in jedem Agenten" — drei Stufen

Dieses Projekt enthält eine für KI-Coding-Assistenten geschriebene AGENTS.md: Nach diesem einen Dokument kann ein Agent das Projekt installieren, Videos erzeugen und Fehlerursachen eingrenzen. Den Lernschritt überspringen? Installieren Sie das Skill-Set. Mehrere Agenten im Wechsel? Dafür gibt es die dritte Stufe.

> 📖 **Official page:** [Ein KI-Agent bedient dieses Projekt](https://video.lichuanyang.top/de/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/de/guides/agent-skills

## Drei Stufen

### 1. Stufe 1: den Agenten auf dieses Repository richten

Das Repository enthält AGENTS.md mit Umgebungsanforderungen, der vierstufigen Deployment-Prüfliste und den gemeinsamen Konventionen (Log-Präfixe, Retry-Modell, i18n-Regeln). Klonen Sie es und geben Sie Ihrem Agenten den Satz unten.

> Lies die AGENTS.md in diesem Projekt, installiere die Abhängigkeiten, konfiguriere den API-Schlüssel und starte den Server.

> Führe die Deployment-Prüfungen aus.

Einschränkung: AGENTS.md liegt im Repository, der Agent muss also darauf zugreifen können — und sie beschreibt Codeänderungen ebenso wie den Betrieb.

### 2. Stufe 2: das Skill-Set installieren

Das Skill-Set bündelt die Alltagsarbeit in drei fertige Skills, damit der Agent das Projekt nicht erst ergründen muss. Es sind nur Dokumentation und kleine Skripte — kein Service-Code, und keine Schlüssel laufen hindurch.

**Die drei Skills**

- Nutzung: bereitstellen, Modus wählen, Aufgabe absenden und beobachten, Artefakte am Manuell-Modus-Checkpoint bearbeiten
- Fehlersuche: die eigentliche Ursache eines Fehlschlags finden und ob er sich zu beheben lohnt
- Beitrag: den Code ändern und den PR durch die CI bringen

**Empfohlen: mit flint installieren**

flint ist ein lokal arbeitender Open-Source-Skill-Manager: Skills an einem Ort halten, einmal registrieren und in jedes Agenten- oder Projektverzeichnis verteilen. Er liest nur lokale Quellen und klont nichts für dich — registriert wird das oben geklonte Verzeichnis. Quelloffen und kostenlos, ein Star ist willkommen.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory
```

**Oder: von Hand kopieren (ohne flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

Dieselben Skills sind einfache Verzeichnisse — kopiere sie nach .agents/skills/ eines Projekts (jeder Agent, der dieses Verzeichnis liest). Der Preis: bei jedem Projekt und jedem neuen Agenten wiederholen.

**Nach der Installation nach Ergebnissen fragen**

- Meine Aufgabe ist fehlgeschlagen — finde die Ursache und sag mir, ob sie sich zu beheben lohnt.
- Das Kreativvideo kam ohne Ton heraus. Ich möchte Erzählung und Untertitel — richte es ein und starte es.
- Nimm meine fertige Aufgabe, verbessere die Storyboard-Prompts und erzeuge nur die betroffenen Teile neu.

- [Skill-Repository](https://github.com/lcy362/agnes-video-generator-skills)
- [Vollständige Anleitung (Repository-Dokumente)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### 3. Stufe 3: ein Skill-Set, alle Agenten

Wenn Sie zwischen Agenten wechseln, registrieren Sie das Skill-Repository einmal in flint, einem lokal arbeitenden Skill-Manager: Er verlinkt oder kopiert die Skills in jedes Agenten- und Projektverzeichnis. Alles läuft lokal — keine Cloud, kein Konto, keine Telemetrie.

- [Flint](https://github.com/lcy362/flint)

## Wo der Agent am meisten hilft: Manuell-Modus

Der Manuell-Modus hält die Pipeline an einem Checkpoint an: Der Agent liest das Artefakt-Manifest, bearbeitet die Datei direkt, zeigt an, welche Folgeschritte neu laufen, und bestätigt. „Erzählung polieren" wird zu einer Anfrage.

- [Manuell-Modus-Anleitung](https://video.lichuanyang.top/de/guides/manual-mode)

## Abgrenzung

- AGENTS.md — für Änderungen am Code dieses Projekts
- Skill-Set — für den Betrieb dieses Projekts
- Diese Seite — die maßgebliche Zusammenfassung, auf die die Website verweist

## Jetzt starten

Ein Agent ist nicht nötig: Das Web-Studio braucht keine Installation, und die selbst gehostete Version kann am meisten.

- [Self-Hosting-Anleitung](https://video.lichuanyang.top/de/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/de/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/de/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top