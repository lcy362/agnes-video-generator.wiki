> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Studio.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Studio) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Studio.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Studio.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Studio.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Studio.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Studio.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Studio.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Studio.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Studio.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Studio.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Studio.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Studio.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Studio.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Studio.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Studio.fa)

# Was bedeutet «Kostenlos KI-Kurzvideos online erstellen»?

KI generiert kostenlos kurze Videos online, und das ist die Art des Gameplays: Sie müssen keine Software herunterladen oder bearbeiten, Sie können einfach eine Textidee (Geschichte, Produkteinführung, mündliches Skript) direkt in den Browser eingeben, und die KI vervollständigt automatisch die Szenenaufteilung. Generieren Sie Videos Abschnitt für Abschnitt und fügen Sie sie schließlich lokal zu einem vollständigen Kurzvideo zusammen. FreeShortVideo Studio (kostenloser Kurzvideo-Workshop) ist der Vertreter dieser Art von Produkten: völlig kostenlos, rein Webseitenbetrieb, KI-Drehbuchautor zerlegt die Kreativität automatisch in 2-5 Szenen, jede Szene generiert unabhängig einen 5-Sekunden-Clip und schließlich in dem Browser Verwenden Sie ffmpeg.wasm, um lokal mit einheitlicher Auflösung zu spleißen und zu exportieren, und es ist während des gesamten Prozesses keine GPU oder Kreditkarte erforderlich.

> 📖 **Official page:** [Was bedeutet «Kostenlos KI-Kurzvideos online erstellen»?](https://video.lichuanyang.top/de/studio)
> 🔗 **原文链接：** https://video.lichuanyang.top/de/studio

## In 3 Schritten kostenlos online ein Kurzvideo erstellen

1. **Idee eingeben**

Beschreiben Sie das Videothema in einem Satz, z. B.: eine heilende Geschichte einer Streunerkatze, die in der Stadt ein warmes Zuhause findet. Je konkreter, desto stimmiger die Szenen.
2. **KI teilt Szenen & erzeugt**

Die KI teilt Ihre Idee in 2-5 Szenen und erzeugt jeden Clip mit Text-zu-Video (agnes-video-2.5-flash), etwa 3-5 Minuten pro Clip, in 16:9, 9:16 oder 1:1.
3. **Verketten & herunterladen**

Sind alle Szenen fertig, wird das Video auf eine einheitliche Auflösung skaliert und lokal zum fertigen Kurzvideo verkettet — mit einem Klick herunterladen.

## Warum hier kostenlos KI-Kurzvideos online erstellen?

- **Völlig kostenlos** — Einfach einen kostenlosen Agnes-API-Key verwenden — keine Abos, keine Kreditkarte, keine versteckten Kosten.
- **Mehrszenen-Geschichten** — Der KI-Drehbuchautor teilt Ihre Idee in 2-5 stimmige Szenen und erzeugt so vollständigere Kurzvideos.
- **Keine Installation, keine GPU** — Läuft komplett im Browser. Die Erzeugung erfolgt in der Cloud; nichts zu installieren und keine High-End-Grafikkarte nötig.
- **Fortsetzen & Aufgabenliste** — Projekte und Fortschritt werden im Browser gespeichert. Unterbrochene Aufgaben lassen sich jederzeit fortsetzen.
- **Automatische Wiederholung** — Fehlgeschlagene Übermittlungen werden mit linearem Backoff wiederholt; das Polling erholt sich automatisch — maximale Erfolgsquote für jede Szene.
- **Vertikal-freundlich** — 9:16-Hochformat eignet sich für TikTok, YouTube Shorts, Instagram Reels und andere vertikale Kurzvideo-Plattformen.

## Web-Studio vs. lokales free-short-video-Paket

| Merkmal | FreeShortVideo Studio (Web) | free-short-video (npm / Docker lokal) |
| --- | --- | --- |
| Einrichtung | Keine Installation – im Browser öffnen | npm-Einzeiler oder Docker-Deploy |
| Ausführung | Cloud-Erzeugung + lokale Browser-Verkettung | Self-Hosting auf Ihrem Rechner |
| KI-Voiceover & Untertitel | Nicht in v1, geplant | Edge-TTS-Voiceover & Untertitel integriert |
| Geeignet für | Kreative ohne Setup-Aufwand | Entwickler & Self-Hoster |
| Kosten | Kostenlos (eigener kostenloser Agnes-Key) | Kostenlos & Open Source (MIT) |

## Gleiche Produktfamilie: das lokale free-short-video-Paket

FreeShortVideo Studio ist die Web-Version der Produktfamilie free-short-video. Die lokale Version erscheint als npm-Paket / Docker-Image mit integriertem KI-Voiceover und Untertiteln, ideal für Entwickler und Kreative, die Self-Hosting bevorzugen. Beide Versionen nutzen dieselben kostenlosen Agnes-KI-Modelle — komplementär und völlig kostenlos.

## FAQ: kostenlos KI-Kurzvideos online erstellen

**Ist FreeShortVideo Studio wirklich kostenlos?**

Ja, völlig kostenlos. Fügen Sie einfach einen kostenlosen Agnes-API-Key im Frontend hinzu (nur in Ihrem Browser gespeichert). Keine Zahlung, keine Kreditkarte.

**Muss ich Software installieren?**

Nein. Es ist ein reines Web-Tool — öffnen Sie es im Browser Ihres Computers oder Handys und legen Sie los. Die Erzeugung erfolgt in der Cloud, die Verkettung lokal in Ihrem Browser.

**Wie lang ist das erzeugte Video?**

Die KI teilt Ihre Idee in 2-5 Szenen, jede erzeugt einen 5-Sekunden-Clip. Das fertige Video ist etwa 10-25 Sekunden lang — ideal für soziale Medien.

**Wie lange dauert die Erzeugung?**

Die Szenenaufteilung dauert etwa 10-20 Sekunden; jeder Videoclip etwa 3-5 Minuten. Szenen werden seriell übermittelt (1 pro Minute) und danach automatisch verkettet.

**Unterstützt es vertikale Videos (9:16)?**

Ja. Wählen Sie 16:9 quer, 9:16 hoch oder 1:1 quadratisch. 9:16 eignet sich für TikTok, YouTube Shorts, Instagram Reels und ähnliche Plattformen.

**Geht meine Aufgabe beim Schließen der Seite verloren?**

Nein. Aufgabenliste und Fortschritt werden im localStorage des Browsers gespeichert. Öffnen Sie die Seite erneut und setzen Sie fort, wo Sie aufgehört haben.

**Kann ich die erzeugten Videos kommerziell nutzen?**

Das hängt von den Bedingungen des verwendeten Agnes-API-Keys ab. Prüfen Sie den Lizenzumfang Ihres Keys vor kommerzieller Nutzung.

**Was ist der Unterschied zum lokalen free-short-video-Paket?**

Die Web-Version braucht keine Einrichtung und funktioniert sofort; die lokale npm-/Docker-Version fügt KI-Voiceover und Untertitel für Self-Hosting hinzu. Beide nutzen dieselben kostenlosen Agnes-KI-Modelle.

## Official Resources

- Official page: https://video.lichuanyang.top/de/studio
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top