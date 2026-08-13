> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fa)

# Écrire des prompts selon les cinq modes

Texte vers vidéo, vidéo longue créative, vidéo manuscrit, vidéo de poésie et présentateur numérique — chaque mode a sa propre façon d'écrire

Avant d'écrire des mots d'invite, réfléchissez clairement au mode que vous souhaitez utiliser: vidéo Vincent (description en un seul paragraphe, vous pouvez également joindre une image de référence pour verrouiller le sujet), longue vidéo créative (histoire + liste de scènes), longue vidéo de manuscrit (l'ensemble du manuscrit est automatiquement séparé), vidéo de poésie (séparer le poème original phrase par phrase pour générer une image) ou diffusion orale numérique (référence à l'image + manuscrit oral, doublage et sous-titres sont automatiquement générés, voir «Narration et sous-titres» pour plus de détails). Les cinq modes d'écriture ont chacun leur propre accent, qui sont discutés un par un ci-dessous. Tous les modes sont soumis au même ensemble de limites: environ 16 requêtes/minute, jusqu'à 720p, jusqu'à 20 secondes pour un seul objectif.

> 📖 **Official page:** [Écrire des prompts selon les cinq modes](https://video.lichuanyang.top/fr/guides/prompt-tips)
> 🔗 **原文链接：** https://video.lichuanyang.top/fr/guides/prompt-tips

## Cinq modes, cinq manières d'écrire

L'attention du prompt diffère avec chaque mode.

| Mode | What to write | Try an example |
| --- | --- | --- |
| Texte vers vidéo (un paragraphe) | Une seule action. Décrire le sujet, le décor, la lumière dans un paragraphe. Jusqu'à 5 secondes par scène. Pour verrouiller le sujet, joignez une image de référence (image vers vidéo). | Exemple : simple texte vers vidéo |
| Vidéo longue créative (multi-scènes) | Une histoire en une ligne + une liste de scènes : temps, lieu, personnage, action, ambiance. Le modèle génère chaque scène et les enchaîne. | Exemple : vidéo longue créative |
| Vidéo manuscrit (longue) | Collez directement l'article ou le manuscrit : l'IA le découpe selon le temps de lecture, génère un visuel par partie, puis ajoute une voix off et des sous-titres unifiés avant l'assemblage. Idéal pour les explications et les contenus de cours. | Exemple : vidéo manuscrit |
| Vidéo de poésie | Saisissez un poème, l'IA le découpe vers par vers : le vers original est lu et sous-titré, les images sont générées selon le sens de chaque vers et assemblées en un court métrage d'ambiance. Parfait pour la poésie classique et l'animation d'atmosphère. | Exemple : vidéo de poésie |
| Présentateur numérique | Visage de référence + texte lu. Le ton vient du texte, la voix off et les sous-titres sont automatiques. Convient aux explications et actualités. | Exemple : présentateur |

## Astuces d'écriture générales

**Écrire concret**

Remplacez les mots abstraits par des mots dessinables. Pas « belle femme », mais une femme qui tourne sur une scène, robe rouge, pluie fine.

**Une phrase, une scène**

Séparez scène et rythme par des points et virgules. Une action par phrase, pas tous les événements enchaînés dans une seule phrase.

**Préciser lumière et angle**

Indiquez la source de lumière, le contraste, la profondeur et l'angle (contour chaud, faible focale). Une bonne lumière améliore nettement la qualité.

**Le style dans la première ligne**

Donnez d'abord le style général du plan : néon cyberpunk, aquarelle… Une fois posé, le tout reste cohérent.

## Erreurs fréquentes

- **Trop de scènes dans le prompt** — « Explosion + course + amour » en une phrase : le modèle choisit une au hasard et le rendu est bancal. Une seule scène à la fois.
- **Seulement des adjectifs** — « Beau, magnifique » est un commentaire, pas une consigne. Convertissez-les en lumière, composition, mouvement, cadrage.
- **Oublier l'identité du sujet** — Si le visage change à chaque scène, le sujet n'est pas verrouillé. Utilisez une image de référence ou répétez les caractéristiques.

## Essayer la démo

Écrivez une ligne selon les astuces, collez-la dans la démo. Gratuit.

- [Ouvrir la démo →](https://video.lichuanyang.top/fr/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/fr/guides/prompt-tips
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top