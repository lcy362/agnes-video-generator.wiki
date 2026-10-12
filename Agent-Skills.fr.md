> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Confier ce projet à un agent IA

De « l'agent lit le projet » à « un jeu de compétences dans chaque agent » — trois niveaux

Ce projet fournit un AGENTS.md écrit pour les assistants de codage IA : après ce seul document, un agent peut installer le projet, produire des vidéos et identifier la cause d'un échec. Pour éviter l'étape « apprendre d'abord », installez le jeu de compétences. Vous alternez entre plusieurs agents ? Un troisième niveau existe.

> 📖 **Official page:** [Confier ce projet à un agent IA](https://video.lichuanyang.top/fr/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/fr/guides/agent-skills

## Trois niveaux

### 1. Niveau 1 : diriger l'agent vers ce dépôt

Le dépôt fournit AGENTS.md : prérequis d'environnement, liste de vérification du déploiement en quatre couches et conventions communes (préfixes de journal, modèle de réessai, règles i18n). Clonez-le, puis donnez la phrase ci-dessous à votre agent.

> Lis le AGENTS.md de ce projet, installe les dépendances, configure la clé API et démarre le serveur.

> Lance les vérifications de déploiement.

Limite : AGENTS.md réside dans le dépôt, l'agent doit donc pouvoir le lire — et il couvre autant la modification du code que son exploitation.

### 2. Niveau 2 : installer le jeu de compétences

Le jeu de compétences regroupe les opérations courantes en trois compétences prêtes à l'emploi, pour que l'agent n'ait pas à découvrir le projet. Ce ne sont que de la documentation et de petits scripts — aucun code du service, et aucune clé n'y transite.

**Les trois compétences**

- Utilisation : déployer, choisir un mode, soumettre et suivre une tâche, modifier les artefacts aux points de contrôle du mode manuel
- Dépannage : établir la vraie cause d'un échec et si elle mérite correction
- Contribution : modifier le code et faire passer la PR par la CI

**Recommandé : installer avec flint**

flint est un gestionnaire de compétences local-first et open source : gardez vos compétences au même endroit, enregistrez-les une fois et déployez-les dans n'importe quel répertoire d'agent ou de projet. Il ne lit que des sources locales et ne clone jamais à votre place : la source à enregistrer est le répertoire cloné ci-dessus. Libre et gratuit, une étoile est bienvenue.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory
```

**Ou : copier à la main (sans flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

Les mêmes compétences sont de simples dossiers : copiez-les dans le .agents/skills/ d'un projet (tout agent qui lit ce dossier). Le revers : à refaire pour chaque projet et chaque nouvel agent.

**Ensuite, demandez des résultats**

- Ma tâche a échoué — trouve la cause et dis-moi si cela vaut la peine de la corriger.
- La vidéo créative est sortie muette. Je veux une narration et des sous-titres — configure et lance.
- Reprends ma tâche terminée, améliore les prompts du storyboard, puis ne régénère que ce qui est impacté.

- [Dépôt des compétences](https://github.com/lcy362/agnes-video-generator-skills)
- [Guide complet (documents du dépôt)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### 3. Niveau 3 : un jeu de compétences, tous les agents

Si vous alternez entre agents, enregistrez le dépôt de compétences dans flint, un gestionnaire de compétences local : il lie ou copie les compétences dans chaque répertoire d'agent et de projet. Tout fonctionne en local — sans cloud, compte ni télémétrie.

- [Flint](https://github.com/lcy362/flint)

## Là où l'agent aide le plus : le mode manuel

Le mode manuel met le pipeline en pause à un point de contrôle : l'agent lit le manifeste des artefacts, modifie le fichier sur place, montre quelles étapes aval seront relancées, puis approuve. « Peaufine la narration » devient une seule demande.

- [Guide du mode manuel](https://video.lichuanyang.top/fr/guides/manual-mode)

## Comment ils diffèrent

- AGENTS.md — pour modifier le code de ce projet
- Le jeu de compétences — pour exploiter ce projet
- Cette page — le résumé de référence cité par le site

## Commencer

Un agent n'est pas obligatoire : le Studio web ne demande aucune installation, et la version auto-hébergée est la plus complète.

- [Guide d'auto-hébergement](https://video.lichuanyang.top/fr/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/fr/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/fr/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top