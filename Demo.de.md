> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Demo.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Demo) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Demo.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Demo.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Demo.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Demo.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Demo.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Demo.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Demo.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Demo.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Demo.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Demo.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Demo.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Demo.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Demo.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Demo.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Demo.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Demo.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Demo.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Demo.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Demo.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Demo.fa)

# Kostenloser Online-KI-Video- & Bildgenerator

Geben Sie einen Prompt ein und generieren Sie sofort KI-Videos und -Bilder

Diese Seite ist der Arbeitsbereich von Agnes Video Generator. Bild, einfaches Video und Kreativvideo sind drei Tabs desselben Werkzeugs. Standard ist das einfache Video. Der Web-Studio-Einstieg öffnet direkt das Kreativvideo. Das Videomodell ist das zeitlich kostenlose Video 2.5 Flash (agnes-video-2.5-flash). Fügen Sie oben einen kostenlosen Agnes-API-Schlüssel ein. Er bleibt nur in diesem Browser.

> 📖 **Official page:** [Kostenloser Online-KI-Video- & Bildgenerator](https://video.lichuanyang.top/de/demo)
> 🔗 **原文链接：** https://video.lichuanyang.top/de/demo

## Online-Demo testen

| Funktion | Details |
| --- | --- |
| Kostenlos, ohne Karte | Die Website berechnet nichts. Ein kostenloser Agnes-API-Schlüssel genügt. |
| Läuft im Browser | Bilder, Einzelclips und das Zusammenfügen passieren auf der Seite. Das Kreativvideo wird im Browser heruntergeladen. |
| Bild | agnes-image-2.5-flash, quadratisch, quer oder hoch. |
| Einfaches Video | Video 2.5 Flash: Text, bis zu 5 Referenzbilder, erstes/letztes Bild. 4–12 Sekunden. Formate 21:9, 16:9, 4:3, 1:1, 3:4, 9:16. |
| Kreativvideo | Eine Idee wird in 2–5 Szenen zu 5, 8, 10 oder 12 Sekunden geteilt und im Browser zusammengefügt. Das Web Studio öffnet diesen Tab. |

## Anwendungsfälle

- **Landschaft & Natur in Bewegung** — Erzeugen Sie fließende Wellen, treibende Wolken, Waldlicht und andere Naturbewegungen aus einem Prompt.
- **Produkt-Promoclips** — Erstellen Sie schnell Produktvorführ-Animationen für E-Commerce oder Landingpages—ohne Aufnahme oder Schnitt.
- **Vertikale Social-Videos** — Erzeugen Sie vertikale 9:16-Clips für TikTok, Reels, Shorts und mehr.
- **KI-Kunst & Illustration** — Verwandeln Sie einen Satz in Konzeptkunst, Poster-Assets oder guofeng-/Cyberpunk-Stile.
- **Konzepte & Blog-Visuals** — Erstellen Sie maßgeschneiderte Visuals und Konzepte für Artikel, Folien und Decks in Sekunden.
- **Avatare & Charaktere** — Skizzieren Sie Charakterporträts, Game-Avatare oder virtuelle Personas aus Text.

## FAQ

**Ist der Generator kostenlos?**

Die Website berechnet nichts und verlangt keine Karte. Sie brauchen einen kostenlosen Agnes-API-Schlüssel. Er liegt nur im localStorage dieses Browsers.

**Muss ich etwas installieren?**

Nein. Alle drei Tabs laufen im Browser. Die Kreativvideo-Montage nutzt ffmpeg.wasm, ffmpeg müssen Sie nicht selbst installieren.

**Welches Modell nutzt das einfache Video, und wie lange dauert es?**

Das Modell ist agnes-video-2.5-flash (Video 2.5 Flash), ein Clip dauert 4–12 Sekunden. Der Status wird alle 30 Sekunden geprüft, höchstens 15 Minuten. Bei ruhiger Gratis-Warteschlange sind es oft wenige Minuten, bei voller Schlange länger.

**Gibt es Referenzbilder und erstes/letztes Bild?**

Ja. Bis zu 5 Referenzbilder, dazu Referenz-Audio-URLs. Beim Frame-Modus ist das erste Bild Pflicht, das letzte optional. Das Seitenverhältnis dieses Modus setzt der Dienst fest auf quadratisch.

**Was unterscheidet Kreativvideo vom einfachen Video?**

Einfaches Video erzeugt einen Clip. Kreativvideo teilt eine Idee in 2–5 Szenen, erzeugt sie und fügt sie im Browser zusammen. Der Web-Studio-Link in der Navigation öffnet Kreativvideo direkt.

**Was bedeutet 503 oder „video queue is full“?**

Die Gratis-Warteschlange ist voll. Es wurde keine Aufgabe angelegt und kein Kontingent verbraucht. Die Seite versucht es automatisch erneut. Wenn sie voll bleibt, versuchen Sie es später. Die Queue-FAQ erklärt den Rest.

**Warum liegt ein 9:16-Video auf der Seite?**

Video 2.5 Flash liefert 9:16 manchmal um 90° gedreht. Der Bildaufbau ist trotzdem hochkant. Drehen Sie die Datei nach dem Download. Das ist ein bekanntes Problem des Dienstes.

## Official Resources

- Official page: https://video.lichuanyang.top/de/demo
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top