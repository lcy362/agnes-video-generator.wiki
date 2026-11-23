> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Studio.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Studio) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Studio.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Studio.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Studio.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Studio.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Studio.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Studio.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Studio.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Studio.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Studio.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Studio.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Studio.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Studio.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Studio.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Studio.fa)

# Que signifie «créer des vidéos courtes en ligne gratuitement avec l'IA»?

L'IA génère gratuitement de courtes vidéos en ligne, ce qui est le jeu: il n'est pas nécessaire de télécharger des logiciels ou de savoir monter, il suffit de saisir directement un texte créatif dans le navigateur (histoires, présentations de produits, scripts oraux), et l'IA complète automatiquement la division de la scène. Générez des vidéos segment par segment et enfin épissez-les localement en courtes vidéos complètes. FreeShortVideo Studio (atelier gratuit de vidéos courtes) est le représentant de ce type de produit: fonctionnement web complet gratuit et pur, les scénaristes d'IA divisent automatiquement la créativité en 2 à 5 scènes, chaque scène génère indépendamment un clip de 5 secondes et enfin le navigateur Utilisez localement ffmpeg.wasm pour l'épissage et l'exportation à résolution unifiée, et aucun GPU ni carte de crédit n'est nécessaire pour tout le processus.

> 📖 **Official page:** [Que signifie «créer des vidéos courtes en ligne gratuitement avec l'IA»?](https://video.lichuanyang.top/fr/studio)
> 🔗 **原文链接：** https://video.lichuanyang.top/fr/studio

## Créer gratuitement une vidéo courte en ligne en 3 étapes

1. **Saisissez votre idée**

Décrivez le thème de votre vidéo en une phrase, ex. : l'histoire d'un chaton errant qui trouve un foyer chaleureux en ville. Plus c'est précis, plus les scènes sont cohérentes.
2. **L'IA découpe et génère**

L'IA découpe votre idée en 2-5 scènes et génère chaque clip avec texte-vers-vidéo (agnes-video-2.5-flash), environ 3-5 minutes par clip, en 16:9, 9:16 ou 1:1.
3. **Assemblez et téléchargez**

Une fois toutes les scènes prêtes, la vidéo est mise à une résolution unifiée et assemblée localement en vidéo courte finale — téléchargement en un clic.

## Pourquoi créer des vidéos courtes gratuitement en ligne ici

- **Entièrement gratuit** — Utilisez simplement une clé Agnes API gratuite — sans abonnement, sans carte bancaire, sans frais cachés.
- **Histoires multi-scènes** — Le scénariste IA découpe votre idée en 2-5 scènes avec une progression cohérente, produisant des vidéos courtes plus complètes.
- **Sans installation ni GPU** — Fonctionne entièrement dans le navigateur. La génération a lieu dans le cloud ; rien à installer et aucune carte graphique haut de gamme.
- **Reprise & liste de tâches** — Les projets et la progression sont enregistrés dans votre navigateur. Les tâches interrompues peuvent être reprises à tout moment.
- **Nouvelle tentative automatique** — Les envois sont réessayés avec un backoff linéaire en cas d'échec ; le sondage récupère automatiquement, maximisant le succès de chaque scène.
- **Pensé pour le format vertical** — La sortie portrait 9:16 convient à TikTok, YouTube Shorts, Instagram Reels et autres plateformes verticales.

## Studio Web vs. paquet free-short-video local

| Critère | FreeShortVideo Studio (Web) | free-short-video (npm / Docker local) |
| --- | --- | --- |
| Installation | Aucune — ouvrir dans un navigateur | npm en une ligne ou déploiement Docker |
| Où ça s'exécute | Génération cloud + assemblage navigateur | Auto-hébergé sur votre machine |
| Voix off & sous-titres IA | Pas en v1, prévu | Voix off Edge-TTS & sous-titres intégrés |
| Pour qui | Les créateurs qui veulent zéro configuration | Développeurs & auto-hébergeurs |
| Coût | Gratuit (avec une clé Agnes gratuite) | Gratuit & open source (MIT) |

## Même famille de produits : le paquet free-short-video local

FreeShortVideo Studio est la version web de la famille de produits free-short-video. La version locale est distribuée comme paquet npm / image Docker avec voix off et sous-titres IA intégrés, idéale pour les développeurs et créateurs qui préfèrent l'auto-hébergement. Les deux versions partagent les mêmes modèles Agnes IA gratuits — complémentaires et entièrement gratuits.

## FAQ : créer des vidéos courtes en ligne gratuitement avec l'IA

**FreeShortVideo Studio est-il vraiment gratuit ?**

Oui, entièrement gratuit. Ajoutez simplement une clé Agnes API gratuite dans le frontend (stockée uniquement dans votre navigateur). Sans paiement, sans carte bancaire.

**Dois-je installer un logiciel ?**

Non. C'est un outil 100% web — ouvrez-le dans le navigateur de votre ordinateur ou téléphone et lancez-vous. La génération a lieu dans le cloud et l'assemblage dans votre navigateur.

**Quelle est la durée de la vidéo générée ?**

L'IA découpe votre idée en 2-5 scènes, chacune produisant un clip de 5 secondes. La vidéo finale fait environ 10-25 secondes, idéale pour les réseaux sociaux.

**Combien de temps prend la génération ?**

Le découpage des scènes prend environ 10-20 secondes ; chaque clip vidéo environ 3-5 minutes. Les scènes sont envoyées en série (1 par minute) et assemblées automatiquement à la fin.

**Prend-il en charge les vidéos verticales (9:16) ?**

Oui. Choisissez 16:9 paysage, 9:16 portrait ou 1:1 carré. Le 9:16 convient à TikTok, YouTube Shorts, Instagram Reels et plateformes similaires.

**Perdrai-je ma tâche en fermant la page ?**

Non. La liste des tâches et la progression sont enregistrées dans le localStorage du navigateur. Rouvrez la page et reprenez là où vous vous étiez arrêté.

**Puis-je utiliser les vidéos générées à des fins commerciales ?**

Cela dépend des conditions de la clé Agnes API que vous utilisez. Vérifiez le périmètre de licence de votre clé avant usage commercial.

**Quelle différence avec le paquet free-short-video local ?**

La version web ne nécessite aucune configuration ; la version locale npm / Docker ajoute la voix off et les sous-titres IA pour l'auto-hébergement. Les deux partagent les mêmes modèles Agnes IA gratuits.

## Official Resources

- Official page: https://video.lichuanyang.top/fr/studio
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top