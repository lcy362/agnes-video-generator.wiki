> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# Kostenlosen Agnes-AI-API-Key erhalten — Komplette Anleitung

Alle KI-Funktionen von Agnes Video Generator werden über die kostenlose Agnes API bereitgestellt. In 3 Minuten registrieren, auf drei Arten konfigurieren und kostenlos KI-Videos erstellen.

> 📖 **Official page:** [Kostenlosen Agnes-AI-API-Key erhalten — Komplette Anleitung](https://video.lichuanyang.top/de/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/de/guides/api-key

## Schritte zum Key

1. **Registrierungsseite öffnen**

Besuchen Sie platform.agnes-ai.com und registrieren Sie sich mit Ihrer E-Mail — komplett kostenlos, keine Kreditkarte nötig.
2. **Schlüsselverwaltung öffnen**

Nach dem Login finden Sie „API Key“ oder „Schlüsselverwaltung“ in der Konsole.
3. **Key erstellen und kopieren**

Klicken Sie auf Erstellen und kopieren Sie Ihren API-Key — eine lange Zeichenkette aus Buchstaben und Zahlen. Bewahren Sie ihn sicher auf.
4. **Kostenlos loslegen**

Fügen Sie den Key in die Web-Oberfläche ein oder setzen Sie ihn als Umgebungsvariable — und generieren Sie unbegrenzt kostenlos Videos. (max. 16 API-Anfragen pro Minute)

## Drei Konfigurationsmöglichkeiten

Wählen Sie eine — Anfänger starten mit Methode 1.

### Methode 1: In Web-Oberfläche einfügen (für Anfänger empfohlen)

Nach dem Start öffnen Sie http://localhost:8765, fügen den Key oben in das Eingabefeld ein und speichern — er wirkt sofort.


### Methode 2: Umgebungsvariable AGNES_API_KEY

Geeignet für Docker und Server-Bereitstellung — der Key landet nicht in der Oberfläche.

```bash
export AGNES_API_KEY="your-api-key"
# Oder vor dem Startbefehl:
AGNES_API_KEY=your-api-key ./start.sh
```

### Methode 3: Per API setzen

Entspricht dem Eintragen in der Web-Oberfläche — gut für Skripte.

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## So prüfen Sie die Konfiguration

- Speichern und direkt generieren — bei falschem Key liefert die Generierung einen 401-Fehler.
- Kopieren Sie keine Leerzeichen mit — ein zusätzliches Leerzeichen bricht die Authentifizierung.

## Wo Sie den Key verwenden können

- Offizielle Online-Demo (ohne Installation — Key einfügen und loslegen)
- Lokal bereitgestellter Agnes Video Generator (siehe Self-Hosting-Anleitung)
- Web-Studio (Szenen im Browser zusammensetzen)
- Direkte Agnes-API-Aufrufe (siehe API-Dokumentation und Aufrufanleitung)

## In 3 Minuten erledigt — jetzt starten

Der schnellste Weg nach Erhalt des Keys ist die offizielle Online-Demo — keine Softwareinstallation nötig.

[Online-Demo öffnen →](https://video.lichuanyang.top/de/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/de/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top