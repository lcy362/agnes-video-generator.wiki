> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fa)

# Voix off & sous-titres : ajouter du son aux vidéos IA

Le mode présentateur fournit une voix TTS et une synchronisation labiale intégrées ; la vidéo classique à partir de texte nécessite d'ajouter voix off et sous-titres vous-même.

Une question fréquente au début : les vidéos générées par IA ont-elles une voix off automatique ? Dois-je ajouter les sous-titres moi-même ? La réponse dépend du mode de génération utilisé. Le mode présentateur génère la voix et la synchronisation labiale automatiquement dans le modèle. La vidéo classique à partir de texte ne produit en revanche que de l'image — ni voix off, ni sous-titres. Ce guide explique les deux cas et où ajouter les sous-titres.

> 📖 **Official page:** [Voix off & sous-titres : ajouter du son aux vidéos IA](https://video.lichuanyang.top/fr/guides/narration-subtitles)
> 🔗 **原文链接：** https://video.lichuanyang.top/fr/guides/narration-subtitles

## Mode présentateur : une seule image de référence suffit pour une vidéo commentée

Le mode présentateur ne nécessite qu'une image de référence d'une personne numérique pour produire une vidéo où une personne parle. La voix off est générée automatiquement par la TTS intégrée et la synchronisation labiale est gérée dans le modèle — aucun enregistrement supplémentaire ni alignement manuel requis. À noter : les scènes multi-personnages et les bibliothèques de mouvements avancées sont disponibles sur des plateformes externes comme HeyGen, Synthesia ou D-ID, et ne font pas partie du mode présentateur ici.

> 💡 Astuce : une image de présentateur plus la TTS intégrée suffisent — aucun outil vocal supplémentaire nécessaire.

## Vidéo classique à partir de texte : pas de voix off par défaut

Si vous transformez simplement un prompt texte en vidéo et que personne ne parle à l'image, le résultat ne contient ni voix automatique ni sous-titres. Vous obtenez uniquement de l'image propre et gérez vous-même la voix off et les sous-titres dans votre outil de montage. Notez aussi les limites de génération : jusqu'à 15–20 secondes par clip, résolution 720p et limite de débit de 16 requêtes par minute.

## Comment ajouter des sous-titres ?

Les clips classiques à partir de texte n'ont pas de sous-titres : ajoutez-les après export avec un éditeur comme CapCut, Premiere ou équivalent. Si vous voulez des sous-titres intégrés, passez au mode présentateur — les vidéos de ce mode incluent des sous-titres synchronisés avec la voix off.

## Essayez dans la démo

La démo en ligne et Studio proposent tous deux un accès au mode présentateur, et /api-docs expose toute l'API. Générez dès maintenant une vidéo commentée à partir d'une seule image.

- [Essayer la démo](https://video.lichuanyang.top/fr/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/fr/guides/narration-subtitles
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top