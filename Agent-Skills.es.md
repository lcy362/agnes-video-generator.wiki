> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Deja que un agente de IA opere este proyecto

Instala una skill y luego describe el resultado que quieres

La skill es autónoma: instala el servicio, produce el vídeo y averigua los fallos por sí misma; este proyecto es solo el motor que maneja. No clonas este repositorio ni memorizas ningún comando.

> 📖 **Official page:** [Deja que un agente de IA opere este proyecto](https://video.lichuanyang.top/es/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/es/guides/agent-skills

## Qué hace: un ciclo

- Instalar: sondear el entorno, pedir consentimiento, instalar el servicio en `~/.agnes-video`, arrancarlo y verificarlo
- Crear: elegir el pipeline, recibir la clave API de forma segura, enviar la tarea e informar del progreso
- Entregar: copiar el archivo al directorio de salida e informar ruta, duración y resolución
- Diagnosticar: ante un fallo, reunir pruebas y clasificarlo como configuración, capacidad del upstream o defecto real
- Corregir: tras tu aprobación, arreglar un defecto pequeño, pasar la pre-verificación y abrir una PR

## Instalación: dos comandos

**Recomendado: instalar con flint**

flint es un gestor de skills local-first y de código abierto: registra esta skill una vez y despliégala en cualquier directorio de agente o proyecto. Solo trabaja con fuentes locales y nunca clona por ti, así que la fuente que registras es el directorio que clonaste arriba. Gratis y abierto; una estrella es bienvenida.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**El agente instala el servicio por su cuenta**

La skill instala y arranca el servicio cuando hace falta, así que no hay que clonar nada antes. El entorno de ejecución, la configuración y los vídeos finales quedan en una misma raíz de datos, y las siguientes ejecuciones no instalan nada.

**O bien: copiar a mano (sin flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

La misma skill es un directorio normal: cópiala en .agents/skills/ de un proyecto (cualquier agente que lea ese directorio puede usarla). El coste: repetirlo por proyecto y por cada agente nuevo.

## Después, pide resultados

- Mi tarea ha fallado: averigua la causa y dime si merece la pena arreglarla.
- El vídeo creativo salió sin sonido. Quiero narración y subtítulos: configúralo y ejecútalo.
- Toma mi tarea terminada, mejora los prompts del guion gráfico y regenera solo lo afectado.

- [Repositorio de habilidades](https://github.com/lcy362/agnes-video-generator-skills)
- [Guía completa (documentación del repositorio)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## Donde más ayuda un agente: el modo manual

El modo manual pausa la canalización en un punto de control: el agente lee el manifiesto de artefactos, edita el archivo in situ, muestra qué pasos posteriores se repetirán y aprueba. «Pule la narración» pasa a ser una sola petición.

- [Guía del modo manual](https://video.lichuanyang.top/es/guides/manual-mode)

## Empieza ahora

El agente no es obligatorio: el Studio web no necesita instalación y la versión autoalojada es la más completa.

- [Guía de autoalojamiento](https://video.lichuanyang.top/es/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/es/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/es/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top