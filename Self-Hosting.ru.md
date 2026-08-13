> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fa)

# Руководство по самостоятельному развёртыванию — 4 способа бесплатно запустить ИИ-генератор видео

Запустите Agnes Video Generator на своём компьютере или сервере: вручную, через Docker, npm или ИИ-агента — выберите любой способ, полностью бесплатно, без GPU.

> 📖 **Official page:** [Руководство по самостоятельному развёртыванию — 4 способа бесплатно запустить ИИ-генератор видео](https://video.lichuanyang.top/ru/guides/self-hosting)
> 🔗 **原文链接：** https://video.lichuanyang.top/ru/guides/self-hosting

## Системные требования

Проверьте требования перед развёртыванием (можно пропустить при выборе Docker — образ уже содержит все зависимости):

- Python 3.10+ (нужен для ручного способа и npm)
- ffmpeg (только для ручного способа; Docker и npm включают его)
- Node.js 18+ (только для способа npm)
- Git (для клонирования репозитория)
- GPU не нужен, большая память не нужна — все ИИ-вычисления происходят в облаке, обычного ноутбука достаточно

## Четыре способа развёртывания

Выберите любой — сервис запустится; откройте http://localhost:8765 в браузере.

### Способ A: ручное развёртывание (start.sh)

Самый традиционный способ — подходит, если вы хотите видеть каждый шаг.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
./start.sh
```

Скрипт автоматически создаст виртуальное окружение, установит зависимости и откроет браузер. Ручной запуск: python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python server.py

### Способ B: развёртывание через Docker

Устанавливать Python и ffmpeg не нужно — одна команда запускает сервис; образы публикуются в GHCR и Docker Hub (linux/amd64 и linux/arm64).

```bash
docker run -d -p 8765:8765 \
  -e AGNES_API_KEY=<ваш-ключ> \
  -v ~/agnes-data/working:/app/.working_dir \
  -v ~/agnes-data/config:/app/.agnes_config \
  ghcr.io/lcy362/free-short-video:latest
```

Пользователям Docker Hub: замените имя образа на lcy362/free-short-video:latest. Обязательно монтируйте обе папки данных, иначе видео и настройки потеряются при пересоздании контейнера. В PowerShell замените \ в конце строк на обратные кавычки `.

### Способ C: развёртывание через npm (CLI)

Одна команда запускает весь сервис — без клонирования и ручной настройки окружения, ffmpeg включён автоматически.

```bash
npx free-short-video
# Или установите глобально и запустите: free-short-video (короткий алиас: fsv)
AGNES_API_KEY=<ваш-ключ> npx free-short-video
```

Опции: --port <n> изменить порт, --host 0.0.0.0 для доступа из локальной сети, --no-open не открывать браузер автоматически. Первый запуск автоматически создаёт виртуальное окружение и устанавливает зависимости.

### Способ D: развёртывание с помощью ИИ-агента

Проект создан для ИИ-помощников программиста — доверьте развёртывание агенту.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
# Затем скажите своему ИИ-агенту:
"Прочитай AGENTS.md этого проекта, установи зависимости, настрой API-ключ и запусти сервис."
```

В проект включено руководство по развёртыванию AGENTS.md с четырёхуровневым чек-листом проверки, который агент выполняет и отчитывается о результатах.

## Как проверить успешность развёртывания

- Браузер открывает (или вы посещаете) http://localhost:8765 — увидели интерфейс Agnes Video Generator, значит всё работает
- Вставьте бесплатный API-ключ вверху страницы и начните генерацию
- Ориентиры по времени: простое видео ≈ 1–3 мин, креативное длинное видео (5 сцен) ≈ 10–20 мин

## Полезные советы

- Возобновление: после сбоя перезапустите сервис и нажмите «Возобновить» на незавершённой задаче в списке
- Папка вывода: все файлы лежат в .working_dir/{timestamp}_{task_id}/; final_video.mp4 — итоговое видео (с озвучкой и субтитрами)
- Порт занят: если порт 8765 занят, выполните lsof -ti:8765 | xargs kill на macOS/Linux; на Windows netstat -ano | findstr :8765 для поиска PID, затем taskkill
- Действует лимит 16 вызовов API в минуту — он существует, чтобы сервис оставался бесплатным; дело не в медленном компьютере

## Не хотите устанавливать?

Откройте официальный сайт и попробуйте онлайн бесплатно — установка не требуется.

[Попробовать онлайн →](https://video.lichuanyang.top)

## Official Resources

- Official page: https://video.lichuanyang.top/ru/guides/self-hosting
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top