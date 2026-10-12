> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fa)

# Tokens gratuits : deux façons d’obtenir une API de modèle de texte sans rien payer

Branchez les modèles gratuits d’AMD Radeon Cloud et d’OpenRouter sur le fournisseur de texte d’Agnes Video Generator et faites tourner scénario IA et prompts sans frais

Depuis la v7.0.0, la couche de génération de texte d’Agnes Video Generator accepte des fournisseurs tiers. Scénario IA, prompts de scène, découpage de poèmes, segmentation de manuscrits et réécriture de prompts d’image ne sont plus obligés de tourner sur le modèle Agnes intégré : ils peuvent tourner sur un modèle gratuit que vous configurez vous-même. Deux options valent le coup aujourd’hui : l’API de modèles gratuite Radeon Cloud d’AMD, et les modèles gratuits d’OpenRouter dont l’ID se termine par `:free`.

> 📖 **Official page:** [Tokens gratuits : deux façons d’obtenir une API de modèle de texte sans rien payer](https://video.lichuanyang.top/fr/guides/free-tokens)
> 🔗 **原文链接：** https://video.lichuanyang.top/fr/guides/free-tokens

## Deux options gratuites

### AMD Radeon Cloud — API de modèles gratuite officielle d’AMD

Pour les modèles de texte, nous recommandons actuellement AMD Radeon Cloud — l’API de modèles gratuite officielle d’AMD. Les modèles gratuits d’autres fournisseurs sont aussi pris en charge (les payants fonctionnent également, mais ne sont pas nécessaires).

- Comment obtenir une clé : connectez-vous à Token Factory et ouvrez Public Free Model APIs (téléphone, e-mail ou connexion GitHub suffisent — aucune carte bancaire requise).
- Choisissez le protocole compatible OpenAI et utilisez la Base URL ci-dessous.
- L’endpoint partagé gratuit propose plusieurs modèles courants (par ex. DeepSeek-V4-Flash, Qwen3.8-Flash-Next, MiniCPM5-1B) ; une seule clé vaut pour tous — vérifiez la liste réelle sur la page.
- À noter : l’endpoint partagé est limité par clé et par IP, avec un plafond quotidien ; il convient au débogage et aux tâches de texte légères, pas à une API de production à forte concurrence.

**Base URL (protocole compatible OpenAI)**: `https://developer.amd.com.cn/radeon/api/v1`

- [Obtenir une clé sur Token Factory](https://developer.amd.com.cn/radeon/modelapis)

### OpenRouter — Passerelle d’agrégation de modèles gratuits

OpenRouter regroupe les modèles de nombreux fournisseurs derrière un seul endpoint compatible OpenAI, et beaucoup disposent d’une variante gratuite : si l’ID du modèle se termine par `:free`, l’appel est gratuit, et une seule clé vaut pour tous les modèles. Pratique pour obtenir plusieurs modèles d’un coup ou comparer leur style d’écriture.

- Comment obtenir une clé : inscrivez-vous sur OpenRouter (connexion Google ou GitHub suffit), puis créez une clé API sur la page Keys — aucune carte bancaire requise.
- Exemples de modèles gratuits : `z-ai/glm-5.2:free`, `qwen/qwen3.8-27b:free`, `google/gemma-4-31b-it:free`, `nvidia/nemotron-3-super-120b-a12b:free` et d’autres ; la liste évolue, consultez la liste officielle des modèles gratuits.
- Limites de débit : les variantes gratuites ont des plafonds par minute et par jour, échelonnés selon les crédits historiquement achetés par le compte, et multiplier les comptes ou les clés ne les contourne pas ; le fournisseur amont peut aussi renvoyer un 429, qu’il suffit de réessayer.
- Utilisation : le protocole est à nouveau compatible OpenAI, la Base URL est ci-dessous, et il suffit d’insérer l’ID du modèle (avec le suffixe `:free`) dans la liste de modèles du fournisseur.

**Base URL (protocole compatible OpenAI)**: `https://openrouter.ai/api/v1`

- [Créer une clé sur OpenRouter](https://openrouter.ai/keys)

## Branchement dans la version auto-hébergée

1. 1. Récupérez une clé gratuite chez AMD ou OpenRouter.
2. 2. Déployez la version auto-hébergée 7.0.0 ou plus récente (le Studio web utilise toujours le modèle de texte Agnes intégré et n’a pas encore ouvert les fournisseurs tiers).
3. 3. Ouvrez l’interface web locale (par défaut http://localhost:8765), allez dans Gestion des fournisseurs, dans les réglages, et cliquez sur Ajouter un fournisseur.
4. 4. Choisissez le protocole compatible OpenAI, collez la Base URL correspondante et votre clé, puis utilisez Récupérer ou saisissez un ID de modèle ; enregistrez et basculez le modèle de texte sur celui de ce fournisseur.

## À garder en tête

- Cette possibilité n’existe pour l’instant que dans la version auto-hébergée (v7.0.0 et plus) : le Studio web utilise toujours le modèle de texte Agnes intégré, le support suivra plus tard.
- Les quotas gratuits sont limités et peuvent changer à tout moment : testez d’abord une petite tâche, puis décidez si vous vous y fiez au quotidien.
- Les clés restent dans votre instance auto-hébergée (ou votre navigateur) et ne sont jamais envoyées à ce site — ne partagez toutefois pas une clé publiquement.
- Les modèles d’image et de vidéo n’ont pas encore d’alternative gratuite satisfaisante, ils ne sont donc pas configurables ; si vous en connaissez un bon, ouvrez une Issue ou une Discussion GitHub.

## Commencez à créer

Une fois le modèle de texte gratuit configuré, scénario IA, prompts de scène et prompts d’image passent par votre propre fournisseur, et la génération vidéo reste gratuite.

- [Ouvrir le Studio web](https://video.lichuanyang.top/fr/studio)
- [Guide d’auto-hébergement](https://video.lichuanyang.top/fr/guides/self-hosting)

## Official Resources

- Official page: https://video.lichuanyang.top/fr/guides/free-tokens
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top