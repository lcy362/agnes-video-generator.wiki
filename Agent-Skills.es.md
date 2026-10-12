> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Deja que un agente de IA opere este proyecto

De «el agente lee el proyecto» a «un conjunto de habilidades en todos los agentes» — tres niveles

Este proyecto incluye un AGENTS.md escrito para asistentes de código con IA: con ese único documento un agente puede instalar el proyecto, producir vídeos y averiguar por qué falló una ejecución. ¿Quieres saltarte el paso de «aprender primero»? Instala el conjunto de habilidades. ¿Alternas entre agentes? Existe un tercer nivel.

> 📖 **Official page:** [Deja que un agente de IA opere este proyecto](https://video.lichuanyang.top/es/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/es/guides/agent-skills

## Tres niveles

### 1. Nivel 1: dirige tu agente a este repositorio

El repositorio incluye AGENTS.md con los requisitos de entorno, la lista de verificación de despliegue de cuatro capas y las convenciones compartidas (prefijos de registro, modelo de reintentos, reglas de i18n). Clónalo y entrega la frase de abajo a tu agente.

> Lee el AGENTS.md de este proyecto, instala las dependencias, configura la clave de API y arranca el servidor.

> Ejecuta las comprobaciones de despliegue.

Limitación: AGENTS.md vive en el repositorio, así que el agente debe poder leerlo, y cubre tanto modificar el código como operarlo.

### 2. Nivel 2: instala el conjunto de habilidades

El conjunto agrupa las operaciones diarias en tres habilidades listas para usar, para que el agente no tenga que descubrir el proyecto. Son solo documentación y scripts pequeños: sin código del servicio y sin que pasen claves por ellos.

**Las tres habilidades**

- Uso: desplegar, elegir modo, enviar y seguir una tarea, editar artefactos en los puntos de control del modo manual
- Diagnóstico: hallar la causa real de un fallo y si merece la pena corregirlo
- Contribución: modificar el código y pasar la PR por la CI

**Recomendado: instalar con flint**

flint es un gestor de habilidades local-first y de código abierto: mantén tus habilidades en un solo lugar, regístralas una vez y despliégalas en cualquier directorio de agente o proyecto. Solo lee fuentes locales y nunca clona por ti: la fuente que registras es el directorio clonado arriba. Libre y gratuito, una estrella es bienvenida.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory
```

**O bien: copiar a mano (sin flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

Las mismas habilidades son carpetas normales: cópialas en el .agents/skills/ de un proyecto (cualquier agente que lea esa carpeta). El precio: repetirlo en cada proyecto y con cada agente nuevo.

**Después, pide resultados**

- Mi tarea ha fallado: averigua la causa y dime si merece la pena arreglarla.
- El vídeo creativo salió sin sonido. Quiero narración y subtítulos: configúralo y ejecútalo.
- Toma mi tarea terminada, mejora los prompts del guion gráfico y regenera solo lo afectado.

- [Repositorio de habilidades](https://github.com/lcy362/agnes-video-generator-skills)
- [Guía completa (documentación del repositorio)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### 3. Nivel 3: un conjunto de habilidades, todos los agentes

Si alternas entre agentes, registra el repositorio de habilidades una vez en flint, un gestor de habilidades local: enlaza o copia las habilidades en cada directorio de agente y de proyecto que uses. Todo funciona en local: sin nube, cuenta ni telemetría.

- [Flint](https://github.com/lcy362/flint)

## Donde más ayuda un agente: el modo manual

El modo manual pausa la canalización en un punto de control: el agente lee el manifiesto de artefactos, edita el archivo in situ, muestra qué pasos posteriores se repetirán y aprueba. «Pule la narración» pasa a ser una sola petición.

- [Guía del modo manual](https://video.lichuanyang.top/es/guides/manual-mode)

## En qué se diferencian

- AGENTS.md — para modificar el código de este proyecto
- El conjunto de habilidades — para operar este proyecto
- Esta página — el resumen autorizado que cita el sitio

## Empieza ahora

El agente no es obligatorio: el Studio web no necesita instalación y la versión autoalojada es la más completa.

- [Guía de autoalojamiento](https://video.lichuanyang.top/es/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/es/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/es/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top