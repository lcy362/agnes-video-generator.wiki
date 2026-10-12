> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fa)

# Kostenlose Tokens: zwei Wege zu Textmodell-APIs ohne Kosten

Verbinden Sie die kostenlosen Modelle von AMD Radeon Cloud und OpenRouter mit dem Textanbieter von Agnes Video Generator und betreiben Sie KI-Drehbuch und Prompts kostenlos

Seit v7.0.0 akzeptiert die Textgenerierungsschicht von Agnes Video Generator Anbieter von Drittanbietern. KI-Drehbuch, Szenen-Prompts, Gedichtaufteilung, Manuskriptsegmentierung und das Umschreiben von Bild-Prompts müssen nicht mehr auf dem integrierten Agnes-Modell laufen — sie können auf einem kostenlosen Modell Ihrer Wahl laufen. Zwei Optionen lohnen sich derzeit: die offizielle kostenlose Modell-API Radeon Cloud von AMD und die kostenlosen Modelle bei OpenRouter, deren ID auf `:free` endet.

> 📖 **Official page:** [Kostenlose Tokens: zwei Wege zu Textmodell-APIs ohne Kosten](https://video.lichuanyang.top/de/guides/free-tokens)
> 🔗 **原文链接：** https://video.lichuanyang.top/de/guides/free-tokens

## Zwei kostenlose Optionen

### AMD Radeon Cloud — Offizielle kostenlose Modell-API von AMD

Für Textmodelle empfehlen wir derzeit AMD Radeon Cloud — die offizielle kostenlose Modell-API von AMD. Kostenlose Modelle anderer Anbieter werden ebenfalls unterstützt (bezahlte funktionieren auch, sind aber nicht nötig).

- So bekommen Sie einen Key: bei Token Factory anmelden und Public Free Model APIs öffnen (Telefon, E-Mail oder GitHub-Login genügt — keine Kreditkarte nötig).
- Wählen Sie das OpenAI-kompatible Protokoll und verwenden Sie die Base URL unten.
- Der kostenlose geteilte Endpunkt bietet mehrere gängige Modelle (z. B. DeepSeek-V4-Flash, Qwen3.8-Flash-Next, MiniCPM5-1B); ein Key gilt für alle — die tatsächliche Liste steht auf der Seite.
- Hinweis: Der geteilte Endpunkt ist pro Key und pro IP begrenzt und hat ein Tageslimit; er eignet sich für Debugging und leichte Textaufgaben, nicht als Produktions-API mit hoher Parallelität.

**Base URL (OpenAI-kompatibles Protokoll)**: `https://developer.amd.com.cn/radeon/api/v1`

- [Key bei Token Factory holen](https://developer.amd.com.cn/radeon/modelapis)

### OpenRouter — Gateway für kostenlose Modelle

OpenRouter bündelt Modelle vieler Anbieter hinter einem OpenAI-kompatiblen Endpunkt, und viele davon haben eine kostenlose Variante: Endet die Modell-ID auf `:free`, lässt sie sich kostenlos aufrufen, und ein Key gilt für alle Modelle. Praktisch, wenn Sie viele Modelle auf einmal wollen oder Schreibstile vergleichen möchten.

- So bekommen Sie einen Key: bei OpenRouter registrieren (Google- oder GitHub-Login genügt) und auf der Keys-Seite einen API-Key anlegen — keine Kreditkarte nötig.
- Beispielhafte kostenlose Modelle: `z-ai/glm-5.2:free`, `qwen/qwen3.8-27b:free`, `google/gemma-4-31b-it:free`, `nvidia/nemotron-3-super-120b-a12b:free` und weitere; die Liste ändert sich laufend, prüfen Sie die offizielle Liste kostenloser Modelle.
- Rate Limits: kostenlose Varianten haben Minuten- und Tageslimits, gestaffelt nach den bisher gekauften Credits, und zusätzliche Konten oder Keys umgehen sie nicht; auch der vorgelagerte Anbieter kann 429 zurückgeben — dann genügt ein neuer Versuch.
- Verwendung: Das Protokoll ist wieder OpenAI-kompatibel, die Base URL steht unten, und Sie tragen nur die Modell-ID (mit `:free`-Suffix) in die Modellliste des Anbieters ein.

**Base URL (OpenAI-kompatibles Protokoll)**: `https://openrouter.ai/api/v1`

- [Key bei OpenRouter erstellen](https://openrouter.ai/keys)

## Anbindung in der selbst gehosteten Version

1. 1. Holen Sie sich einen kostenlosen Key bei AMD oder OpenRouter.
2. 2. Betreiben Sie die selbst gehostete Version 7.0.0 oder neuer (das Web-Studio nutzt weiterhin das integrierte Agnes-Textmodell und hat Drittanbieter noch nicht freigeschaltet).
3. 3. Öffnen Sie die lokale Web-UI (standardmäßig http://localhost:8765), gehen Sie in den Einstellungen zu Anbieter-Verwaltung und klicken Sie auf Anbieter hinzufügen.
4. 4. Wählen Sie das OpenAI-kompatible Protokoll, fügen Sie die passende Base URL und Ihren Key ein, nutzen Sie Abrufen oder tragen Sie eine Modell-ID ein; speichern Sie und stellen Sie das Textmodell auf das Modell dieses Anbieters um.

## Worauf Sie achten sollten

- Diese Möglichkeit gibt es derzeit nur in der selbst gehosteten Version (v7.0.0 und neuer): Das Web-Studio nutzt weiterhin das integrierte Agnes-Textmodell, die Unterstützung folgt später.
- Kostenlose Kontingente sind begrenzt und können sich jederzeit ändern: testen Sie zuerst eine kleine Aufgabe und entscheiden Sie dann, ob Sie sich täglich darauf verlassen.
- Keys liegen nur in Ihrer selbst gehosteten Instanz (oder Ihrem Browser) und werden nicht auf diese Website hochgeladen — teilen Sie einen Key aber nicht öffentlich.
- Für Bild- und Videomodelle gibt es noch keine passende kostenlose Alternative, daher sind sie nicht konfigurierbar; wenn Sie ein gutes Modell kennen, öffnen Sie ein GitHub Issue oder eine Discussion.

## Jetzt kreativ werden

Ist das kostenlose Textmodell konfiguriert, laufen KI-Drehbuch, Szenen-Prompts und Bild-Prompts über Ihren eigenen Anbieter, und die Videoerzeugung bleibt kostenlos.

- [Web-Studio öffnen](https://video.lichuanyang.top/de/studio)
- [Self-Hosting-Anleitung](https://video.lichuanyang.top/de/guides/self-hosting)

## Official Resources

- Official page: https://video.lichuanyang.top/de/guides/free-tokens
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top