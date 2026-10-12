> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fa)

# Gratis tokens: twee manieren om tekstmodel-API’s gratis te gebruiken

Koppel de gratis modellen van AMD Radeon Cloud en OpenRouter aan de tekstprovider van Agnes Video Generator en draai AI-scenario’s en prompts zonder kosten

Sinds v7.0.0 accepteert de tekstgeneratielaag van Agnes Video Generator externe providers. AI-scenario, scèneprompts, gedichtopsplitsing, manuscriptsegmentatie en het herschrijven van beeldprompts hoeven niet meer op het ingebouwde Agnes-model te draaien — ze kunnen op een gratis model draaien dat je zelf instelt. Twee opties zijn nu de moeite waard: de officiële gratis modellen-API Radeon Cloud van AMD en de gratis modellen bij OpenRouter waarvan het ID op `:free` eindigt.

> 📖 **Official page:** [Gratis tokens: twee manieren om tekstmodel-API’s gratis te gebruiken](https://video.lichuanyang.top/nl/guides/free-tokens)
> 🔗 **原文链接：** https://video.lichuanyang.top/nl/guides/free-tokens

## Twee gratis opties

### AMD Radeon Cloud — Officiële gratis modellen-API van AMD

Voor tekstmodellen adviseren we nu AMD Radeon Cloud — de officiële gratis modellen-API van AMD. Gratis modellen van andere aanbieders worden ook ondersteund (betaalde werken ook, maar zijn niet nodig).

- Zo krijg je een key: log in bij Token Factory en open Public Free Model APIs (telefoon, e-mail of GitHub-login volstaat — geen creditcard nodig).
- Kies het OpenAI-compatibele protocol en gebruik de Base URL hieronder.
- Het gratis gedeelde endpoint biedt meerdere gangbare modellen (bijv. DeepSeek-V4-Flash, Qwen3.8-Flash-Next, MiniCPM5-1B); één key werkt voor alle — check de actuele lijst op de pagina.
- Let op: het gedeelde endpoint is beperkt per key en per IP en heeft een daglimiet; het is geschikt voor debuggen en lichte teksttaken, niet als productie-API met hoge gelijktijdigheid.

**Base URL (OpenAI-compatibel protocol)**: `https://developer.amd.com.cn/radeon/api/v1`

- [Key ophalen bij Token Factory](https://developer.amd.com.cn/radeon/modelapis)

### OpenRouter — Gateway voor gratis modellen

OpenRouter bundelt modellen van veel aanbieders achter één OpenAI-compatibel endpoint, en veel daarvan hebben een gratis variant: eindigt het model-ID op `:free`, dan kun je het gratis aanroepen, en één key werkt voor alle modellen. Handig als je in één keer veel modellen wilt of schrijfstijlen wilt vergelijken.

- Zo krijg je een key: meld je aan bij OpenRouter (Google- of GitHub-login volstaat) en maak een API-key aan op de Keys-pagina — geen creditcard nodig.
- Voorbeelden van gratis modellen: `z-ai/glm-5.2:free`, `qwen/qwen3.8-27b:free`, `google/gemma-4-31b-it:free`, `nvidia/nemotron-3-super-120b-a12b:free` en meer; de lijst verandert regelmatig, dus check de officiële lijst met gratis modellen.
- Limieten: gratis varianten hebben limieten per minuut en per dag, in tiers op basis van het historisch gekochte tegoed, en extra accounts of keys omzeilen die niet; de upstream-aanbieder kan ook een 429 teruggeven, en opnieuw proberen volstaat dan.
- Gebruik: het protocol is weer OpenAI-compatibel, de Base URL staat hieronder, en je zet alleen het model-ID (met `:free`-achtervoegsel) in de modellenlijst van de provider.

**Base URL (OpenAI-compatibel protocol)**: `https://openrouter.ai/api/v1`

- [Key aanmaken bij OpenRouter](https://openrouter.ai/keys)

## Koppelen in de zelfgehoste versie

1. 1. Haal een gratis key bij AMD of OpenRouter.
2. 2. Draai de zelfgehoste versie 7.0.0 of nieuwer (de web-Studio gebruikt nog het ingebouwde Agnes-tekstmodel en heeft externe providers nog niet opengesteld).
3. 3. Open de lokale web-UI (standaard http://localhost:8765), ga naar Providerbeheer in de instellingen en klik op Provider toevoegen.
4. 4. Kies het OpenAI-compatibele protocol, plak de bijbehorende Base URL en je key, gebruik Ophalen of typ een model-ID; sla op en zet het tekstmodel op het model van die provider.

## Om te onthouden

- Deze mogelijkheid zit voorlopig alleen in de zelfgehoste versie (v7.0.0 en nieuwer): de web-Studio gebruikt nog het ingebouwde Agnes-tekstmodel, ondersteuning volgt later.
- Gratis quota zijn beperkt en kunnen op elk moment veranderen: probeer eerst een kleine taak en beslis daarna of je er dagelijks op vertrouwt.
- Keys staan alleen in je zelfgehoste instantie (of browser) en worden niet naar deze site geüpload — deel een key wel niet openbaar.
- Voor beeld- en videomodellen is er nog geen passend gratis alternatief, dus die zijn niet te configureren; ken je een goed model, open dan een GitHub Issue of Discussion.

## Begin met maken

Zodra het gratis tekstmodel is ingesteld, lopen AI-scenario, scèneprompts en beeldprompts via je eigen provider, en blijft videogeneratie gratis.

- [Web-Studio openen](https://video.lichuanyang.top/nl/studio)
- [Zelf-hostinggids](https://video.lichuanyang.top/nl/guides/self-hosting)

## Official Resources

- Official page: https://video.lichuanyang.top/nl/guides/free-tokens
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top