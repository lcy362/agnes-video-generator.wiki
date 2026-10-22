> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Confier ce projet à un agent IA

Installez une compétence, puis décrivez simplement le résultat voulu

La compétence est autonome : elle installe le service, produit la vidéo et détermine les causes d'échec elle-même ; ce projet n'est que le moteur qu'elle pilote. Vous ne clonez pas ce dépôt et n'apprenez aucune commande.

> 📖 **Official page:** [Confier ce projet à un agent IA](https://video.lichuanyang.top/fr/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/fr/guides/agent-skills

## Ce qu'elle fait : une boucle

- Installer : sonder la machine, obtenir l'accord, installer le service dans `~/.agnes-video`, le démarrer et le vérifier
- Créer : choisir le pipeline, recevoir la clé API en sécurité, soumettre la tâche et suivre la progression
- Livrer : copier le fichier dans le dossier de sortie et indiquer chemin, durée et résolution
- Diagnostiquer : en cas d'échec, rassembler les preuves et classer en configuration, capacité amont ou vrai défaut
- Corriger : après votre accord, corriger un petit défaut, lancer la pré-vérification et ouvrir une PR

## Installation : deux commandes

**Recommandé : installer avec flint**

flint est un gestionnaire de compétences local-first et open source : enregistrez cette compétence une fois et déployez-la dans n'importe quel dossier d'agent ou de projet. Il ne travaille qu'avec des sources locales et ne clone jamais à votre place — la source à enregistrer est donc le dossier cloné ci-dessus. Gratuit et open source ; une étoile est bienvenue.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**L'agent installe le service lui-même**

La compétence installe et démarre le service à la demande : rien à cloner au préalable. Exécution, configuration et vidéos finales restent dans une même racine de données, et les lancements suivants n'installent rien.

**Ou : copier à la main (sans flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

La même compétence n'est qu'un dossier : copiez-la dans .agents/skills/ d'un projet (tout agent qui lit ce dossier peut l'utiliser). Le prix à payer : la répéter pour chaque projet et chaque nouvel agent.

## Ensuite, demandez des résultats

- Ma tâche a échoué — trouve la cause et dis-moi si cela vaut la peine de la corriger.
- La vidéo créative est sortie muette. Je veux une narration et des sous-titres — configure et lance.
- Reprends ma tâche terminée, améliore les prompts du storyboard, puis ne régénère que ce qui est impacté.

- [Dépôt des compétences](https://github.com/lcy362/agnes-video-generator-skills)
- [Guide complet (documents du dépôt)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## Là où l'agent aide le plus : le mode manuel

Le mode manuel met le pipeline en pause à un point de contrôle : l'agent lit le manifeste des artefacts, modifie le fichier sur place, montre quelles étapes aval seront relancées, puis approuve. « Peaufine la narration » devient une seule demande.

- [Guide du mode manuel](https://video.lichuanyang.top/fr/guides/manual-mode)

## Commencer

Un agent n'est pas obligatoire : le Studio web ne demande aucune installation, et la version auto-hébergée est la plus complète.

- [Guide d'auto-hébergement](https://video.lichuanyang.top/fr/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/fr/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/fr/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top