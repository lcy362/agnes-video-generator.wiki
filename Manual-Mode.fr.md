> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fa)

# Guide du mode manuel

Pause aux points de contrôle pour vérifier ou affiner les artefacts — auto pour la vibe, manuel pour une sortie précise.

Agnes Video Generator propose désormais un mode manuel : le mode automatique exécute tout le pipeline en une passe, idéal pour « donner une idée et générer librement ». Le mode manuel met en pause aux points de contrôle choisis, pour confirmer, modifier ou régénérer les artefacts intermédiaires — parfait pour une création avec un résultat cible clair, et vous pouvez confier les artefacts à une IA externe plus puissante ou à d’autres outils.

> 📖 **Official page:** [Guide du mode manuel](https://video.lichuanyang.top/fr/guides/manual-mode)
> 🔗 **原文链接：** https://video.lichuanyang.top/fr/guides/manual-mode

## Mode automatique vs mode manuel

Les deux modes partagent le même pipeline — seule différence : s’arrêter ou non en cours de route :

### Mode automatique — vibe video generating

Saisissez une idée et tout le pipeline s’exécute en une passe : storyboard → références → clips → narration → sous-titres → final, sans intervention.

- Idéal pour générer librement à partir d’une idée (vibe video generating)
- Zéro travail manuel, sortie en un clic
- Un peu d’aléatoire — parfait pour explorer des idées

### Mode manuel — precise output

Pause aux points de contrôle pour confirmer ou affiner chaque artefact. Ajustez le storyboard, peaufinez la narration, corrigez les sous-titres, affinez les clips — ou confiez les artefacts à une IA externe plus puissante et réinjectez le résultat.

- Idéal pour une sortie clairement spécifiée
- Chaque étape peut être prévisualisée, modifiée ou régénérée
- Compatible avec une IA externe plus puissante / ffmpeg / PIL

## Où le mode manuel fait pause

Les points de pause diffèrent selon le type de tâche : les longues vidéos créatives (creative) prennent en charge des points de contrôle fins — chaque étape produisant un artefact peut faire pause ; manuscrit, poésie, présentateur et autres types utilisent les points standards. Cochez les points souhaités à la création de la tâche :

### Points de contrôle fins (Vidéo créative)

- **Analyse d’images image_analysis** — Analyser les références et les images de fin
- **Histoire story** — Générer l’intrigue
- **Script script** — Générer le storyboard et le texte de narration
- **Référence personnage character_ref** — Générer l’image de référence du personnage
- **Prompts d’images de fin end_frame_prompts** — Générer les prompts d’images de fin pour chaque scène
- **Images de fin end_frame_gen** — Prégénérer les images de fin
- **Clips videos** — Prévisualiser et affiner le clip de chaque scène
- **Narration audio** — Écouter la voix off ; polir le texte avant re-synthèse si besoin
- **Sous-titres subtitle** — Vérifier le timing et les retours à la ligne
- **Final final** — Confirmer la vidéo finale composée

### Points de contrôle standards (Manuscrit / Poésie / Présentateur)

- **Storyboard scenes** — Vérifier ou optimiser le scénario, les descriptions visuelles et le texte de narration
- **Références references** — Vérifier l’image de référence du personnage (présentateur)
- **Clips videos** — Prévisualiser et affiner le clip de chaque scène
- **Narration audio** — Écouter la voix off ; polir le texte avant re-synthèse si besoin
- **Sous-titres subtitle** — Vérifier le timing et les retours à la ligne
- **Final final** — Confirmer la vidéo finale composée

## Quatre façons de traiter un artefact

En pause à un point de contrôle, choisissez une façon de traiter l’artefact courant :

- **🤖 L’IA modifie pour moi** — Saisissez une demande (ex. « rendre la scène 2 plus cinématique »), le modèle modifie, vérifiez le diff et appliquez.
- **✏️ Je modifie moi-même** — Copiez le chemin de l’artefact, modifiez-le localement (JSON / sous-titres / images / vidéo), puis cliquez sur « modifié, continuer ».
- **🤝 Agent externe** — Copiez le prompt de collaboration vers un agent local plus puissant (ex. TraeCode / CodeBuddy CLI), réinjectez le résultat et continuez.
- **💻 Éditeur en ligne** — Modifiez les artefacts textuels (script / narration / sous-titres) directement dans l’éditeur, comparez avec l’original à tout moment, enregistrez et continuez.

## Seules les étapes concernées sont relancées

Après une modification, le système relance précisément via le graphe de dépendances des artefacts : modifier la narration → seulement audio/sous-titres/final ; modifier les descriptions visuelles → seulement références/vidéos/final. Les artefacts non concernés sont conservés.

## Bascule à tout moment pendant l’exécution

Une tâche auto passe en manuel en un clic (pause au prochain point sûr) ; une tâche manuelle en pause repasse en auto (efface les points de pause et va jusqu’au bout immédiatement).

## Comment choisir : auto ou manuel ?

Pas de réponse unique — choisissez ce qui vous convient :

- Sortie rapide & exploration d’idées → mode automatique, génération fluide
- Attentes visuelles / de style / de voix claires → mode manuel, réglage fin de chaque artefact
- Résultat au-delà du défaut du modèle → mode manuel + IA externe plus puissante ou outils

## Points de pause par défaut

Les points de pause par défaut sont préremplis selon le type de tâche à la création (ajoutables/retirables ; les non cochés passent automatiquement) :

- Vidéo créative : histoire, script, référence personnage, clips, sous-titres
- Manuscrit / Poésie : storyboard, clips, sous-titres
- Présentateur : storyboard, clips

## Où le mode manuel n’est pas pris en charge

Les types texte-vers-vidéo simple (prise unique) et image simple ne prennent pas en charge le mode manuel (les artefacts ne sont listés qu’après achèvement).

## Réutilisez vos propres Skills

Plus vous travaillez en mode manuel, plus vos prompts, scripts et flux se répètent. Regroupez-les en Skills réutilisables pour qu'ils s'appliquent à n'importe quel agent ou outil IA.

Flint — un gestionnaire de compétences IA open source, local-first, du même auteur — centralise, étiquette, déduplique et déploie vos Skills dans n'importe quel répertoire d'agent ou de projet via des liens symboliques/des copies. Vos fichiers, vos atouts — jamais verrouillés.

- [Découvrir Flint sur GitHub](https://github.com/lcy362/flint)

## Commencer à créer

La démo en ligne utilise le mode automatique ; le mode manuel est une fonctionnalité de bureau — téléchargez-la et choisissez « Manuel » à la création d’une tâche pour vivre les pauses de contrôle.

- [Ouvrir la démo en ligne](https://video.lichuanyang.top/fr/demo)
- [Télécharger la version bureau](https://github.com/lcy362/agnes-video-generator)

## Official Resources

- Official page: https://video.lichuanyang.top/fr/guides/manual-mode
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top