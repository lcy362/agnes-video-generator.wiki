> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Пусть проект обслуживает AI-агент

От «агент читает проект» до «один набор навыков во всех агентах» — три уровня

В проекте есть AGENTS.md, написанный для AI-ассистентов: прочитав этот документ, агент установит проект, сгенерирует видео и разберётся, почему запуск не удался. Хотите избавить агента от изучения проекта — установите набор навыков. Работаете с несколькими агентами — есть третий уровень.

> 📖 **Official page:** [Пусть проект обслуживает AI-агент](https://video.lichuanyang.top/ru/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/ru/guides/agent-skills

## Три уровня

### 1. Уровень 1: укажите агенту на этот репозиторий

В репозитории есть AGENTS.md: требования к окружению, четырёхуровневый чек-лист проверки развёртывания и общие соглашения (префиксы логов, модель повторов, правила i18n). Склонируйте проект и передайте агенту фразу ниже.

> Прочитай AGENTS.md в этом проекте, установи зависимости, настрой API-ключ и запусти сервер.

> Выполни проверку развёртывания.

Ограничение: AGENTS.md лежит в репозитории, поэтому агент должен иметь к нему доступ — и он описывает изменение проекта не меньше, чем работу с ним.

### 2. Уровень 2: установите набор навыков

Набор навыков превращает повседневные операции в три готовых навыка, чтобы агенту не пришлось изучать проект. Это только документация и небольшие скрипты — без кода сервиса, и ключи через них не проходят.

**Три навыка**

- Использование: развёртывание, выбор режима, создание задачи и наблюдение, правка артефактов в контрольных точках ручного режима
- Диагностика: выяснить настоящую причину сбоя и стоит ли его исправлять
- Вклад: изменить код проекта и провести PR через CI

**Рекомендуется: установка через flint**

flint — локальный менеджер навыков с открытым кодом: держите навыки в одном месте, зарегистрируйте их один раз и раздавайте в любой каталог агента или проекта. Он читает только локальные источники и сам ничего не клонирует — источником будет каталог, склонированный выше. Открыто и бесплатно, звезда приветствуется.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory
```

**Или: скопировать вручную (без flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

Те же навыки — обычные каталоги: скопируйте их в .agents/skills/ проекта (подходит любому агенту, читающему этот каталог). Минус: повторять для каждого проекта и каждого нового агента.

**После установки просите результат**

- Моя задача завершилась с ошибкой — выясни причину и скажи, стоит ли её исправлять.
- Креативное видео получилось без звука. Мне нужны озвучка и субтитры — настрой и запусти.
- Возьми мою готовую задачу, улучши подсказки раскадровки и перегенерируй только затронутое.

- [Репозиторий навыков](https://github.com/lcy362/agnes-video-generator-skills)
- [Полное руководство (документация репозитория)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### 3. Уровень 3: один набор навыков для всех агентов

Если вы переключаетесь между агентами, зарегистрируйте репозиторий навыков в flint — локальном менеджере навыков: он раздаёт навыки в каждый каталог агента и проекта через symlink или копирование. Всё работает локально: без облака, аккаунта и телеметрии.

- [Flint](https://github.com/lcy362/flint)

## Где агент особенно полезен: ручной режим

Ручной режим останавливает конвейер в контрольной точке: агент читает манифест артефактов, правит файл на месте, показывает, какие шаги перезапустятся, и подтверждает. «Отшлифуй озвучку» становится одной просьбой.

- [Руководство по ручному режиму](https://video.lichuanyang.top/ru/guides/manual-mode)

## Чем они различаются

- AGENTS.md — для изменения кода этого проекта
- Набор навыков — для работы с этим проектом
- Эта страница — авторитетное описание для сайта

## Начните сейчас

Агент не обязателен: веб-Studio не требует установки, а самостоятельный хостинг даёт максимум возможностей.

- [Самостоятельный хостинг](https://video.lichuanyang.top/ru/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/ru/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/ru/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top