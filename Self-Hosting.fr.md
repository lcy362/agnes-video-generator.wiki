> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fa)

# Guide d'auto-hébergement — 4 façons gratuites d'exécuter le générateur de vidéos IA

Exécutez Agnes Video Generator sur votre propre ordinateur ou serveur : manuel, Docker, npm ou agent IA — choisissez une méthode, entièrement gratuit, sans GPU.

> 📖 **Official page:** [Guide d'auto-hébergement — 4 façons gratuites d'exécuter le générateur de vidéos IA](https://video.lichuanyang.top/fr/guides/self-hosting)
> 🔗 **原文链接：** https://video.lichuanyang.top/fr/guides/self-hosting

## Prérequis système

Vérifiez ces prérequis avant le déploiement (inutile avec Docker — l'image embarque toutes les dépendances) :

- Python 3.10+ (requis pour les méthodes manuelle et npm)
- ffmpeg (méthode manuelle uniquement ; Docker et npm l'incluent)
- Node.js 18+ (méthode npm uniquement)
- Git (pour cloner le dépôt)
- Aucun GPU, aucune grande mémoire requis — tous les calculs IA se font dans le cloud, un simple ordinateur portable suffit

## Quatre méthodes de déploiement

Choisissez-en une, le service démarre ; ouvrez http://localhost:8765 dans votre navigateur.

### Méthode A : déploiement manuel (start.sh)

La méthode la plus classique — idéale si vous voulez comprendre chaque étape.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
./start.sh
```

Le script crée automatiquement un environnement virtuel, installe les dépendances et ouvre le navigateur. Démarrage manuel : python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python server.py

### Méthode B : déploiement Docker

Aucune installation de Python ou ffmpeg — une seule commande ; les images sont publiées sur GHCR et Docker Hub (linux/amd64 et linux/arm64).

```bash
docker run -d -p 8765:8765 \
  -e AGNES_API_KEY=<votre-clé> \
  -v ~/agnes-data/working:/app/.working_dir \
  -v ~/agnes-data/config:/app/.agnes_config \
  ghcr.io/lcy362/free-short-video:latest
```

Utilisateurs de Docker Hub : remplacez le nom de l'image par lcy362/free-short-video:latest. Montez impérativement les deux répertoires de données, sinon vos vidéos et réglages seront perdus à la recréation du conteneur. Dans PowerShell, remplacez les \ de fin de ligne par des accents graves `.

### Méthode C : déploiement npm (CLI)

Une commande démarre tout le service — sans clonage, sans configuration manuelle, ffmpeg inclus automatiquement.

```bash
npx free-short-video
# Ou installez globalement et lancez : free-short-video (alias court : fsv)
AGNES_API_KEY=<votre-clé> npx free-short-video
```

Options : --port <n> pour changer le port, --host 0.0.0.0 pour l'accès au réseau local, --no-open pour ne pas ouvrir le navigateur automatiquement. Le premier lancement crée l'environnement virtuel et installe les dépendances automatiquement.

### Méthode D : déploiement assisté par agent IA

Le projet est conçu pour les assistants de programmation IA — laissez un agent gérer le déploiement.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
# Puis dites à votre agent IA :
"Lisez le AGENTS.md de ce projet, installez les dépendances, configurez la clé API, puis démarrez le service."
```

Le projet fournit un guide de déploiement AGENTS.md avec une checklist de vérification en quatre couches que l'agent exécute et rapporte.

## Comment vérifier le déploiement

- Le navigateur s'ouvre (ou vous visitez) http://localhost:8765 — voir l'interface Agnes Video Generator signifie succès
- Collez votre clé API gratuite en haut de la page et lancez une génération
- Repères de temps : vidéo simple ≈ 1–3 min, vidéo longue créative (5 scènes) ≈ 10–20 min

## Conseils d'utilisation

- Reprise : après une interruption, redémarrez le service et cliquez sur « Reprendre » sur la tâche inachevée dans la liste
- Dossier de sortie : tous les artefacts sont dans .working_dir/{horodatage}_{task_id}/ ; final_video.mp4 est la vidéo finale (avec narration et sous-titres)
- Port occupé : si le port 8765 est pris, exécutez lsof -ti:8765 | xargs kill sur macOS/Linux ; sur Windows, netstat -ano | findstr :8765 pour trouver le PID puis taskkill
- Il y a une limite de 16 appels API par minute — c'est pour garder le service gratuit ; ce n'est pas que votre ordinateur est lent

## Pas envie d'installer ?

Ouvrez le site officiel et essayez en ligne gratuitement — aucune installation nécessaire.

[Essayer en ligne →](https://video.lichuanyang.top)

## Official Resources

- Official page: https://video.lichuanyang.top/fr/guides/self-hosting
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top