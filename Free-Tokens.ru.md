> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fa)

# Бесплатные токены: два способа получить API текстовых моделей даром

Подключите бесплатные модели AMD Radeon Cloud и OpenRouter к поставщику текста Agnes Video Generator и запускайте AI-сценариста и промпты бесплатно

С версии 7.0.0 слой генерации текста Agnes Video Generator принимает сторонних поставщиков. AI-сценарист, промпты сцен, разбивка стихов, сегментация рукописей и переписывание промптов для изображений больше не обязаны работать на встроенной модели Agnes — их можно отдать бесплатной модели, которую вы настроите сами. Ниже два варианта, которые стоит использовать уже сейчас: официальный бесплатный API моделей AMD Radeon Cloud и бесплатные модели OpenRouter с ID, оканчивающимся на `:free`.

> 📖 **Official page:** [Бесплатные токены: два способа получить API текстовых моделей даром](https://video.lichuanyang.top/ru/guides/free-tokens)
> 🔗 **原文链接：** https://video.lichuanyang.top/ru/guides/free-tokens

## Два бесплатных варианта

### AMD Radeon Cloud — Официальный бесплатный API моделей AMD

Для текстовых моделей мы сейчас рекомендуем AMD Radeon Cloud — официальный бесплатный API моделей AMD. Подключение бесплатных моделей других поставщиков тоже поддерживается (платные тоже работают, но необходимости в них нет).

- Как получить ключ: войдите в Token Factory и откройте Public Free Model APIs (достаточно телефона, e-mail или входа через GitHub — банковская карта не нужна).
- Выберите протокол, совместимый с OpenAI, и используйте base URL ниже.
- Бесплатный общий эндпоинт даёт несколько распространённых моделей (например, DeepSeek-V4-Flash, Qwen3.8-Flash-Next, MiniCPM5-1B); один ключ работает для всех — актуальный список смотрите на странице.
- Важно: общий эндпоинт ограничен по ключу и по IP, есть суточный лимит; он подходит для отладки и лёгких текстовых задач, но не для продакшена с высокой нагрузкой.

**Base URL (протокол, совместимый с OpenAI)**: `https://developer.amd.com.cn/radeon/api/v1`

- [Получить ключ в Token Factory](https://developer.amd.com.cn/radeon/modelapis)

### OpenRouter — Шлюз-агрегатор бесплатных моделей

OpenRouter объединяет модели множества поставщиков за одним совместимым с OpenAI эндпоинтом, и у многих есть бесплатный вариант: если ID модели оканчивается на `:free`, её можно вызывать бесплатно, а один ключ работает для всех моделей. Удобно, когда нужно сразу много моделей или хочется сравнить их стиль.

- Как получить ключ: зарегистрируйтесь в OpenRouter (достаточно входа через Google или GitHub) и создайте API-ключ на странице Keys — карта не нужна.
- Примеры бесплатных моделей: `z-ai/glm-5.2:free`, `qwen/qwen3.8-27b:free`, `google/gemma-4-31b-it:free`, `nvidia/nemotron-3-super-120b-a12b:free` и другие; список меняется, сверяйтесь с официальным перечнем бесплатных моделей.
- Лимиты: у бесплатных вариантов есть ограничения запросов в минуту и в сутки, уровень зависит от исторически купленных кредитов, и дополнительные аккаунты или ключи их не обходят; вышестоящий поставщик тоже может вернуть 429 — тогда достаточно повторить запрос.
- Как использовать: протокол снова совместим с OpenAI, base URL ниже, а в список моделей поставщика достаточно вписать ID модели (с суффиксом `:free`).

**Base URL (протокол, совместимый с OpenAI)**: `https://openrouter.ai/api/v1`

- [Создать ключ в OpenRouter](https://openrouter.ai/keys)

## Подключение в self-hosted-версии

1. 1. Получите бесплатный ключ в AMD или OpenRouter.
2. 2. Разверните self-hosted-версию 7.0.0 или новее (веб-Studio пока использует встроенную текстовую модель Agnes и не открывает сторонних поставщиков).
3. 3. Откройте локальный Web UI (по умолчанию http://localhost:8765), перейдите в «Управление поставщиками» в настройках и нажмите «Добавить поставщика».
4. 4. Выберите протокол, совместимый с OpenAI, вставьте соответствующий base URL и ключ, затем нажмите «Получить» или впишите ID модели; сохраните и переключите текстовую модель на модель этого поставщика.

## Что стоит учитывать

- Сейчас эта возможность есть только в self-hosted-версии (v7.0.0 и новее): веб-Studio по-прежнему использует встроенную текстовую модель Agnes, поддержка появится позже.
- Бесплатные квоты ограничены и могут меняться в любой момент: сначала попробуйте небольшую задачу, а потом решайте, полагаться ли на них постоянно.
- Ключ хранится только в вашем self-hosted экземпляре (или браузере) и не отправляется на этот сайт — но не делитесь ключом публично.
- Для изображений и видео подходящей бесплатной альтернативы пока не нашлось, поэтому они не настраиваются; если знаете хорошую модель — создайте Issue или Discussion на GitHub.

## Начать создание

После настройки бесплатной текстовой модели AI-сценарист, промпты сцен и промпты изображений работают через вашего поставщика, а генерация видео остаётся бесплатной.

- [Открыть веб-Studio](https://video.lichuanyang.top/ru/studio)
- [Руководство по самостоятельному хостингу](https://video.lichuanyang.top/ru/guides/self-hosting)

## Official Resources

- Official page: https://video.lichuanyang.top/ru/guides/free-tokens
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top