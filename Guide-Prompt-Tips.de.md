> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fa)

# Prompts für die fünf Modi schreiben

Text zu Video, kreatives langes Video, Manuskript-Video, Poesie-Video und digitaler Moderator — jeder Modus hat seine eigene Schreibweise

Bevor Sie die Aufforderung schreiben, denken Sie darüber nach, welchen Modus Sie verwenden möchten: Vincent-Video (einzelne Beschreibung, kann auch ein Referenzbild beigefügt werden, um den Hauptkörper zu sperren), kreatives langes Video (Handlung + Szenenliste), langes Manuskriptvideo (automatisch das gesamte Manuskript). Teilen Sie Abschnitte), Gedichtvideo (Teilen Sie das Originalgedicht Satz für Satz auf, um Bilder zu generieren) oder digitale Sendung (siehe Bildbild + mündliches Manuskript, Synchronisation und Untertitel werden automatisch generiert, siehe „Erzählung und Untertitel "für Einzelheiten). Jeder der fünf Schreibmodi hat seinen eigenen Schwerpunkt und wird nacheinander einzeln erörtert. Alle Modi unterliegen dem gleichen Satz von Grenzen: ca. 16 Anfragen/Minute, bis zu 720p, bis zu 4–12 Sekunden für ein einzelnes Objektiv.

> 📖 **Official page:** [Prompts für die fünf Modi schreiben](https://video.lichuanyang.top/de/guides/prompt-tips)
> 🔗 **原文链接：** https://video.lichuanyang.top/de/guides/prompt-tips

## Fünf Modi, fünf Schreibarten

Der Fokus des Prompts ist in jedem Modus anders.

| Mode | What to write | Try an example |
| --- | --- | --- |
| Text zu Video (ein Absatz) | Beschreibe die Szene in einem Absatz: Motiv, Aktion, Umgebung, Licht. Schreib eine Zeile, wie ein Sprecher. Meist eine Szene, bis zu 5 Sekunden. Zum Fixieren des Motivs kann ein Referenzbild angehängt werden. | Beispiel: einfaches Textvideo |
| Kreatives langes Video (Mehrfach-Schnitt) | Eine einzeilige Geschichte + eine Liste von Szenen: Zeit, Ort, Person, Aktion, Stimmung. Das Modell erzeugt jede Szene und reiht sie aneinander. | Beispiel: kreatives langes Video |
| Manuskript-Video (lang) | Fügen Sie den ganzen Artikel direkt ein: Die KI teilt ihn nach Lesedauer auf, generiert Bilder pro Abschnitt und fügt dann einheitliche Erzählung und Untertitel hinzu, bevor alles zusammengefügt wird. Ideal für Erklärvideos und Kursinhalte. | Beispiel: Manuskript-Video |
| Poesie-Video | Geben Sie ein Gedicht ein, die KI zerlegt es Zeile für Zeile: Der Originalvers wird vorgelesen und untertitelt, die Bilder entstehen nach dem Sinn jeder Zeile und werden zu einem stimmungsvollen Kurzfilm zusammengefügt. Ideal für klassische Poesie und Stimmungsanimation. | Beispiel: Poesie-Video |
| Digitaler Moderator | Referenzgesicht + vorgetragener Text. Das Gesicht kommt vom Bild, der Ton vom Text; Stimme und Untertitel sind automatisch. Geeignet für Nachrichten und Erklärungen. | Beispiel: Moderator |

## Allgemeine Schreibtipps

**Konkret schreiben**

Wandle abstrakte Wörter in ein zeichenbares Bild. Nicht eine gute Frau, sondern eine Frau in rotem Kleid auf einer regennassen Plattform, die sich dreht.

**Ein Satz, eine Szene**

Teile Szene und Rhythmus mit Punkt und Semikolon; jede Aktion in einem eigenen Satz. Stopfe nicht drei Ereignisse in einen Satz.

**Licht und Winkel**

Nenne Lichtquelle, Kontrast, Tiefe und Kamerawinkel. Gutes Licht hebt die Qualität schnell.

**Den Stil in der ersten Zeile**

Setze in der ersten Zeile den Stil für das ganze Video: Neon-Cyberpunk, Aquarell oder mehr. Danach bleiben alle Szenen zusammen.

## Häufige Fehler

- **Viele Szenen in einem Prompt** — Explosion, Jagd und Liebe in einem Satz — das Modell wählt eine zufällige Szene und das Ergebnis ist chaotisch. Schreib immer nur eine Szene.
- **Nur Adjektive** — Frei nur Adjektive ist ein Kommentar, kein Befehl. Mach daraus Licht, Raum, Aktion und Bild.
- **Das Motiv nicht sicherstellen** — Wenn das Gesicht in jedem Clip wechselt, ist das Motiv nicht festgelegt. Nutze ein Referenzbild oder wiederhole die Merkmale.

## In der Demo testen

Schreib eine Zeile nach den Tipps, fügte sie in die Demo ein — kostenlos.

- [Web-Version](https://video.lichuanyang.top/de/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/de/guides/prompt-tips
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top