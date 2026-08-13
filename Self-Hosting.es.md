> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fa)

# Guía de autoalojamiento: 4 formas gratuitas de ejecutar el generador de video IA

Ejecuta Agnes Video Generator en tu propio ordenador o servidor: manual, Docker, npm o agente IA — elige cualquiera, totalmente gratis, sin GPU.

> 📖 **Official page:** [Guía de autoalojamiento: 4 formas gratuitas de ejecutar el generador de video IA](https://video.lichuanyang.top/es/guides/self-hosting)
> 🔗 **原文链接：** https://video.lichuanyang.top/es/guides/self-hosting

## Requisitos del sistema

Comprueba estos requisitos antes de desplegar (se omiten con Docker, la imagen ya incluye todas las dependencias):

- Python 3.10+ (necesario para los métodos manual y npm)
- ffmpeg (solo método manual; Docker y npm lo incluyen)
- Node.js 18+ (solo método npm)
- Git (para clonar el repositorio)
- Sin GPU ni gran memoria — todo el cálculo IA ocurre en la nube, un portátil normal es suficiente

## Cuatro métodos de despliegue

Elige uno y el servicio arranca; abre http://localhost:8765 en tu navegador.

### Método A: despliegue manual (start.sh)

La forma más tradicional, ideal si quieres ver cada paso de lo que ocurre.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
./start.sh
```

El script crea automáticamente un entorno virtual, instala dependencias y abre el navegador. Inicio manual: python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python server.py

### Método B: despliegue con Docker

Sin instalar Python ni ffmpeg: una sola orden arranca el servicio; las imágenes se publican en GHCR y Docker Hub (linux/amd64 y linux/arm64).

```bash
docker run -d -p 8765:8765 \
  -e AGNES_API_KEY=<tu-clave> \
  -v ~/agnes-data/working:/app/.working_dir \
  -v ~/agnes-data/config:/app/.agnes_config \
  ghcr.io/lcy362/free-short-video:latest
```

Usuarios de Docker Hub: sustituye el nombre de la imagen por lcy362/free-short-video:latest. Monta siempre los dos directorios de datos, si no tus vídeos y ajustes se perderán al recrear el contenedor. En PowerShell, sustituye las \ de fin de línea por acentos graves `.

### Método C: despliegue con npm (CLI)

Una orden arranca todo el servicio: sin clonar, sin configurar el entorno, ffmpeg incluido automáticamente.

```bash
npx free-short-video
# O instala globalmente y ejecuta: free-short-video (alias corto: fsv)
AGNES_API_KEY=<tu-clave> npx free-short-video
```

Opciones: --port <n> para cambiar el puerto, --host 0.0.0.0 para acceso desde la red local, --no-open para no abrir el navegador automáticamente. El primer inicio crea el entorno virtual e instala dependencias automáticamente.

### Método D: despliegue asistido por agente IA

El proyecto está diseñado para asistentes de programación IA: deja que un agente haga el despliegue.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
# Luego dile a tu agente IA:
"Lee el AGENTS.md de este proyecto, instala las dependencias, configura la clave API y arranca el servicio."
```

El proyecto incluye una guía de despliegue AGENTS.md con una lista de verificación de cuatro capas que el agente ejecuta y reporta.

## Cómo comprobar el despliegue

- El navegador se abre (o visitas) http://localhost:8765 — ver la interfaz de Agnes Video Generator significa éxito
- Pega tu clave API gratuita arriba en la página y empieza a generar
- Referencia de tiempos: vídeo simple ≈ 1–3 min, vídeo largo creativo (5 escenas) ≈ 10–20 min

## Consejos de uso

- Reanudar: tras una interrupción, reinicia el servicio y pulsa «Reanudar» en la tarea inacabada de la lista
- Directorio de salida: todos los archivos están en .working_dir/{timestamp}_{task_id}/; final_video.mp4 es el vídeo final (con narración y subtítulos)
- Puerto ocupado: si el 8765 está en uso, ejecuta lsof -ti:8765 | xargs kill en macOS/Linux; en Windows usa netstat -ano | findstr :8765 para hallar el PID y luego taskkill
- Hay un límite de 16 llamadas API por minuto — existe para mantener el servicio gratuito; no es que tu ordenador sea lento

## ¿No quieres instalar?

Abre el sitio web oficial y pruébalo en línea gratis — sin necesidad de instalación.

[Pruébalo en línea →](https://video.lichuanyang.top)

## Official Resources

- Official page: https://video.lichuanyang.top/es/guides/self-hosting
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top