> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Пусть проект обслуживает AI-агент

Установите один навык — дальше просто опишите результат

Навык самостоятелен: он сам развернёт сервис, сделает видео и разберёт сбой, а этот проект — лишь движок, которым он управляет. Клонировать репозиторий и запоминать команды не нужно.

> 📖 **Official page:** [Пусть проект обслуживает AI-агент](https://video.lichuanyang.top/ru/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/ru/guides/agent-skills

## Что он делает: один цикл

- Установка: проверить окружение, получить согласие, развернуть сервис в `~/.agnes-video`, запустить и проверить
- Создание: выбрать конвейер, безопасно принять ключ API, отправить задачу и сообщать о ходе
- Выдача: скопировать файл в каталог вывода и сообщить путь, длительность и разрешение
- Диагностика: при сбое собрать доказательства и классифицировать причину — конфигурация, ёмкость апстрима или реальный дефект
- Исправление: с вашего согласия поправить небольшой дефект, прогнать проверки и открыть PR

## Установка: две команды

**Рекомендуется: установка через flint**

flint — локальный менеджер навыков с открытым кодом: зарегистрируйте навык один раз и раздавайте его в любой каталог агента или проекта. Он читает только локальные источники и сам ничего не клонирует — источником будет каталог, склонированный выше. Открыто и бесплатно, звезда приветствуется.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**Агент сам устанавливает сервис**

Навык сам устанавливает и запускает сервис по требованию — заранее клонировать репозиторий не нужно. Среда, конфигурация и готовые видео лежат в одном корне данных, а при следующих запусках ничего не устанавливается.

**Или: скопировать вручную (без flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

Тот же навык — обычный каталог: скопируйте его в .agents/skills/ проекта (подходит любому агенту, читающему этот каталог). Минус: повторять для каждого проекта и каждого нового агента.

## После установки просите результат

- Моя задача завершилась с ошибкой — выясни причину и скажи, стоит ли её исправлять.
- Креативное видео получилось без звука. Мне нужны озвучка и субтитры — настрой и запусти.
- Возьми мою готовую задачу, улучши подсказки раскадровки и перегенерируй только затронутое.

- [Репозиторий навыков](https://github.com/lcy362/agnes-video-generator-skills)
- [Полное руководство (документация репозитория)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## Где агент особенно полезен: ручной режим

Ручной режим останавливает конвейер в контрольной точке: агент читает манифест артефактов, правит файл на месте, показывает, какие шаги перезапустятся, и подтверждает. «Отшлифуй озвучку» становится одной просьбой.

- [Руководство по ручному режиму](https://video.lichuanyang.top/ru/guides/manual-mode)

## Начните сейчас

Агент не обязателен: веб-Studio не требует установки, а самостоятельный хостинг даёт максимум возможностей.

- [Самостоятельный хостинг](https://video.lichuanyang.top/ru/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/ru/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/ru/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top