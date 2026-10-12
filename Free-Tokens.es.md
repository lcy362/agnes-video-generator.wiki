> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fa)

# Tokens gratis: dos formas de conseguir APIs de modelos de texto sin pagar

Conecta los modelos gratuitos de AMD Radeon Cloud y OpenRouter al proveedor de texto de Agnes Video Generator y ejecuta guion con IA y prompts sin coste

Desde la v7.0.0, la capa de generación de texto de Agnes Video Generator acepta proveedores externos. Guion con IA, prompts de escena, división de poemas, segmentación de manuscritos y reescritura de prompts de imagen ya no tienen que ejecutarse en el modelo Agnes integrado: pueden hacerlo en un modelo gratuito que configures tú. Hay dos opciones que merecen la pena ahora mismo: la API de modelos gratuita Radeon Cloud de AMD y los modelos gratis de OpenRouter cuyo ID termina en `:free`.

> 📖 **Official page:** [Tokens gratis: dos formas de conseguir APIs de modelos de texto sin pagar](https://video.lichuanyang.top/es/guides/free-tokens)
> 🔗 **原文链接：** https://video.lichuanyang.top/es/guides/free-tokens

## Dos opciones gratuitas

### AMD Radeon Cloud — API de modelos gratuita oficial de AMD

Para modelos de texto recomendamos ahora AMD Radeon Cloud — la API de modelos gratuita oficial de AMD. También se admiten modelos gratuitos de otros proveedores (los de pago funcionan igual, pero no hacen falta).

- Cómo obtener una clave: inicia sesión en Token Factory y abre Public Free Model APIs (basta con teléfono, correo o inicio de sesión con GitHub; no hace falta tarjeta).
- Elige el protocolo compatible con OpenAI y usa la Base URL de abajo.
- El endpoint compartido gratuito ofrece varios modelos habituales (por ejemplo DeepSeek-V4-Flash, Qwen3.8-Flash-Next, MiniCPM5-1B); una sola clave sirve para todos: consulta la lista real en la página.
- Aviso: el endpoint compartido tiene límites por clave y por IP, con tope diario; sirve para depurar y para tareas de texto ligeras, no como API de producción con alta concurrencia.

**Base URL (protocolo compatible con OpenAI)**: `https://developer.amd.com.cn/radeon/api/v1`

- [Obtener una clave en Token Factory](https://developer.amd.com.cn/radeon/modelapis)

### OpenRouter — Pasarela de agregación de modelos gratis

OpenRouter agrupa modelos de muchos proveedores tras un único endpoint compatible con OpenAI, y buena parte tienen variante gratuita: si el ID del modelo termina en `:free` puedes llamarlo gratis, y una sola clave sirve para todos. Viene bien cuando quieres muchos modelos de golpe o comparar su estilo de escritura.

- Cómo obtener una clave: regístrate en OpenRouter (basta con Google o GitHub) y crea una clave API en la página Keys; no hace falta tarjeta.
- Ejemplos de modelos gratis: `z-ai/glm-5.2:free`, `qwen/qwen3.8-27b:free`, `google/gemma-4-31b-it:free`, `nvidia/nemotron-3-super-120b-a12b:free` y más; la lista cambia con el tiempo, así que consulta la lista oficial de modelos gratuitos.
- Límites: las variantes gratuitas tienen topes por minuto y por día, escalonados según los créditos comprados históricamente por la cuenta, y crear más cuentas o claves no los evita; el proveedor de origen también puede devolver un 429, y basta con reintentar.
- Cómo usarlo: el protocolo vuelve a ser compatible con OpenAI, la Base URL está abajo, y solo tienes que poner el id del modelo (con el sufijo `:free`) en la lista de modelos del proveedor.

**Base URL (protocolo compatible con OpenAI)**: `https://openrouter.ai/api/v1`

- [Crear una clave en OpenRouter](https://openrouter.ai/keys)

## Conectarlo en la versión autoalojada

1. 1. Consigue una clave gratuita en AMD o OpenRouter.
2. 2. Despliega la versión autoalojada 7.0.0 o posterior (el Studio web sigue usando el modelo de texto Agnes integrado y aún no abre proveedores externos).
3. 3. Abre la interfaz web local (por defecto http://localhost:8765), entra en Gestión de proveedores, en los ajustes, y pulsa Añadir proveedor.
4. 4. Elige el protocolo compatible con OpenAI, pega la Base URL correspondiente y tu clave, usa Obtener o escribe un id de modelo; guarda y cambia el modelo de texto al de ese proveedor.

## Ten en cuenta

- Esta posibilidad existe por ahora solo en la versión autoalojada (v7.0.0 y posteriores): el Studio web sigue usando el modelo de texto Agnes integrado y llegará más adelante.
- Las cuotas gratuitas son limitadas y pueden cambiar en cualquier momento: prueba primero una tarea pequeña y luego decide si confiar en ellas a diario.
- Las claves se guardan solo en tu instancia autoalojada (o tu navegador) y no se suben a este sitio; aun así, no compartas una clave en público.
- Los modelos de imagen y vídeo aún no tienen una alternativa gratuita adecuada, así que no se pueden configurar; si conoces uno bueno, abre un Issue o una Discussion en GitHub.

## Empieza a crear

Con el modelo de texto gratuito configurado, el guion con IA, los prompts de escena y los de imagen pasan por tu propio proveedor, y la generación de vídeo sigue siendo gratuita.

- [Abrir el Studio web](https://video.lichuanyang.top/es/studio)
- [Guía de autoalojamiento](https://video.lichuanyang.top/es/guides/self-hosting)

## Official Resources

- Official page: https://video.lichuanyang.top/es/guides/free-tokens
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top