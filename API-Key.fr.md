> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# Obtenir une clé API Agnes AI gratuite — Guide complet

Toutes les capacités IA d'Agnes Video Generator reposent sur l'API Agnes gratuite. Inscrivez-vous en 3 minutes, configurez de trois façons, créez des vidéos IA à coût zéro.

> 📖 **Official page:** [Obtenir une clé API Agnes AI gratuite — Guide complet](https://video.lichuanyang.top/fr/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/fr/guides/api-key

## Comment obtenir la clé

1. **Ouvrir la page d'inscription**

Allez sur platform.agnes-ai.com et inscrivez-vous avec votre e-mail — entièrement gratuit, sans carte bancaire.
2. **Ouvrir la gestion des clés**

Après connexion, trouvez « API Key » ou « Gestion des clés » dans la console.
3. **Créer et copier la clé**

Cliquez sur créer, puis copiez votre clé API — une longue chaîne de lettres et de chiffres. Conservez-la précieusement.
4. **Commencer à l'utiliser gratuitement**

Collez la clé dans l'interface Web ou définissez-la en variable d'environnement, puis générez des vidéos gratuitement, sans limite. (16 requêtes API max par minute)

## Trois façons de configurer

Choisissez-en une — les débutants commencent par la méthode 1.

### Méthode 1 : coller dans l'interface Web (recommandé aux débutants)

Après le démarrage, ouvrez http://localhost:8765, collez la clé dans le champ en haut de la page et enregistrez — effet immédiat.


### Méthode 2 : variable d'environnement AGNES_API_KEY

Idéale pour Docker et les déploiements serveur — la clé n'apparaît jamais dans l'interface.

```bash
export AGNES_API_KEY="your-api-key"
# Ou devant la commande de lancement :
AGNES_API_KEY=your-api-key ./start.sh
```

### Méthode 3 : configurer via l'API

Équivalent au remplissage dans l'interface Web — pratique pour les scripts.

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## Comment vérifier que la clé fonctionne

- Enregistrez puis lancez une génération — si la clé est erronée, la génération renvoie une erreur 401.
- Ne copiez pas d'espaces supplémentaires autour de la clé ; un espace parasite casse l'authentification.

## Où utiliser la clé

- Démo en ligne du site officiel (sans installation — collez la clé et c'est parti)
- Agnes Video Generator déployé localement (voir le guide d'auto-hébergement)
- Studio Web (assemblez les scènes dans votre navigateur)
- Appels directs à l'API Agnes (voir la documentation et le guide d'appel)

## Réglé en 3 minutes — lancez-vous

Une fois la clé en main, le plus rapide est la démo en ligne officielle — aucun logiciel à installer.

[Ouvrir la démo en ligne →](https://video.lichuanyang.top/fr/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/fr/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top