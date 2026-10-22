> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Ein KI-Agent bedient dieses Projekt

Einmal einen Skill installieren, danach nur noch das gewünschte Ergebnis beschreiben

Der Skill ist eigenständig: er installiert den Dienst, erzeugt das Video und findet Fehlerursachen selbst; dieses Projekt ist nur die Engine, die er bedient. Sie klonen dieses Repository nicht und lernen keinen Befehl auswendig.

> 📖 **Official page:** [Ein KI-Agent bedient dieses Projekt](https://video.lichuanyang.top/de/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/de/guides/agent-skills

## Was er tut: ein Kreislauf

- Installieren: Umgebung prüfen, Zustimmung einholen, den Dienst unter `~/.agnes-video` einrichten, starten und verifizieren
- Erzeugen: Pipeline wählen, API-Schlüssel sicher entgegennehmen, Aufgabe einreichen und Fortschritt melden
- Liefern: Datei in das Ausgabeverzeichnis kopieren und Pfad, Dauer und Auflösung nennen
- Diagnostizieren: bei Fehlern Belege sammeln und als Konfiguration, Upstream-Kapazität oder echten Defekt einordnen
- Beheben: nach Ihrer Zustimmung einen kleinen Defekt beheben, die Vorprüfung laufen lassen und einen PR öffnen

## Installation: zwei Befehle

**Empfohlen: mit flint installieren**

flint ist ein lokal-first, quelloffener Skills-Manager: einmal registrieren und den Skill in jedes Agenten- oder Projektverzeichnis ausliefern. Er arbeitet nur mit lokalen Quellen und klont nie für Sie — die Quelle ist also das oben geklonte Verzeichnis. Kostenlos und offen; ein Stern ist willkommen.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**Der Agent installiert den Dienst selbst**

Der Skill installiert und startet den Dienst bei Bedarf, es muss also nichts vorab geklont werden. Laufzeit, Konfiguration und fertige Videos liegen in einem Datenstamm, und spätere Läufe installieren nichts.

**Oder: von Hand kopieren (ohne flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

Derselbe Skill ist ein normales Verzeichnis: in .agents/skills/ eines Projekts kopieren (jeder Agent, der dieses Verzeichnis liest, kann ihn nutzen). Der Preis: pro Projekt und pro neuem Agenten wiederholen.

## Nach der Installation nach Ergebnissen fragen

- Meine Aufgabe ist fehlgeschlagen — finde die Ursache und sag mir, ob sie sich zu beheben lohnt.
- Das Kreativvideo kam ohne Ton heraus. Ich möchte Erzählung und Untertitel — richte es ein und starte es.
- Nimm meine fertige Aufgabe, verbessere die Storyboard-Prompts und erzeuge nur die betroffenen Teile neu.

- [Skill-Repository](https://github.com/lcy362/agnes-video-generator-skills)
- [Vollständige Anleitung (Repository-Dokumente)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## Wo der Agent am meisten hilft: Manuell-Modus

Der Manuell-Modus hält die Pipeline an einem Checkpoint an: Der Agent liest das Artefakt-Manifest, bearbeitet die Datei direkt, zeigt an, welche Folgeschritte neu laufen, und bestätigt. „Erzählung polieren" wird zu einer Anfrage.

- [Manuell-Modus-Anleitung](https://video.lichuanyang.top/de/guides/manual-mode)

## Jetzt starten

Ein Agent ist nicht nötig: Das Web-Studio braucht keine Installation, und die selbst gehostete Version kann am meisten.

- [Self-Hosting-Anleitung](https://video.lichuanyang.top/de/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/de/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/de/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top