> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# Obtén una clave API de Agnes AI gratis — Guía completa

Todas las capacidades IA de Agnes Video Generator funcionan con la API gratuita de Agnes. Regístrate en 3 minutos, configura de tres formas y empieza a crear vídeos IA a coste cero.

> 📖 **Official page:** [Obtén una clave API de Agnes AI gratis — Guía completa](https://video.lichuanyang.top/es/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/es/guides/api-key

## Cómo obtener la clave

1. **Abre la página de registro**

Ve a platform.agnes-ai.com y regístrate con tu correo — totalmente gratis, sin tarjeta de crédito.
2. **Abre la gestión de claves**

Tras iniciar sesión, busca «API Key» o «Gestión de claves» en la consola.
3. **Crea y copia tu clave**

Haz clic en crear y copia tu clave API — una larga cadena de letras y números. Guárdala en un lugar seguro.
4. **Empieza a usarla gratis**

Pega la clave en la interfaz Web o configúrala como variable de entorno, y empieza a generar vídeos gratis, sin límites. (máx. 16 peticiones API por minuto)

## Tres formas de configurarla

Elige una — los principiantes empiezan con el método 1.

### Método 1: pegar en la interfaz Web (recomendado para principiantes)

Tras arrancar el servicio, abre http://localhost:8765, pega la clave en el campo superior y guarda — surte efecto de inmediato.


### Método 2: variable de entorno AGNES_API_KEY

Ideal para Docker y despliegues de servidor — la clave nunca aparece en la interfaz.

```bash
export AGNES_API_KEY="your-api-key"
# O delante del comando de inicio:
AGNES_API_KEY=your-api-key ./start.sh
```

### Método 3: configurar vía API

Equivalente a rellenar la interfaz Web — práctico para configuración con scripts.

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## Cómo verificar que la clave funciona

- Guárdala y empieza a generar — si la clave es incorrecta, la generación devuelve un error 401.
- No copies espacios extra alrededor de la clave; un espacio suelto rompe la autenticación.

## Dónde usar la clave

- Demo en línea del sitio oficial (sin instalación — pega la clave y listo)
- Agnes Video Generator desplegado localmente (ver la guía de autoalojamiento)
- Studio Web (monta escenas en tu navegador)
- Llamadas directas a la API de Agnes (ver la documentación y la guía de llamadas)

## Listo en 3 minutos — empieza a crear

Con la clave en mano, la forma más rápida de probarlo es la demo en línea oficial — sin instalar nada.

[Abrir la demo en línea →](https://video.lichuanyang.top/es/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/es/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top