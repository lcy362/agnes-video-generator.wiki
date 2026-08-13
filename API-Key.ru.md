> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# Бесплатный API-ключ Agnes AI — полное руководство

Все ИИ-возможности Agnes Video Generator работают на бесплатном API Agnes. Зарегистрируйтесь за 3 минуты, настройте тремя способами и начните создавать ИИ-видео бесплатно.

> 📖 **Official page:** [Бесплатный API-ключ Agnes AI — полное руководство](https://video.lichuanyang.top/ru/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/ru/guides/api-key

## Как получить ключ

1. **Откройте страницу регистрации**

Перейдите на platform.agnes-ai.com и зарегистрируйтесь по почте — полностью бесплатно, без банковской карты.
2. **Откройте управление ключами**

После входа найдите «API Key» или «Управление ключами» в консоли.
3. **Создайте и скопируйте ключ**

Нажмите «Создать» и скопируйте API-ключ — длинную строку из букв и цифр. Храните в безопасном месте.
4. **Начните использовать бесплатно**

Вставьте ключ в веб-интерфейс или задайте как переменную окружения — и генерируйте видео бесплатно, без ограничений. (макс. 16 запросов в минуту)

## Три способа настройки

Выберите любой — новичкам рекомендуем способ 1.

### Способ 1: вставить в веб-интерфейс (рекомендуется новичкам)

После запуска откройте http://localhost:8765, вставьте ключ в поле вверху страницы и сохраните — он действует сразу.


### Способ 2: переменная окружения AGNES_API_KEY

Подходит для Docker и серверного развёртывания — ключ не попадает в интерфейс.

```bash
export AGNES_API_KEY="your-api-key"
# Или перед командой запуска:
AGNES_API_KEY=your-api-key ./start.sh
```

### Способ 3: настройка через API

Эквивалентно заполнению в веб-интерфейсе — удобно для скриптов.

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## Как проверить, что ключ работает

- Сохраните и запустите генерацию — при неверном ключе генерация вернёт ошибку 401.
- Не копируйте лишние пробелы вокруг ключа — лишний пробел ломает авторизацию.

## Где использовать ключ

- Онлайн-демо на официальном сайте (без установки — вставьте ключ и вперёд)
- Локально развёрнутый Agnes Video Generator (см. руководство по самостоятельному развёртыванию)
- Веб-студия (собирайте сцены в браузере)
- Прямые вызовы API Agnes (см. документацию и руководство по вызовам)

## Готово за 3 минуты — начинайте творить

Получив ключ, быстрее всего попробовать в официальном онлайн-демо — устанавливать ничего не нужно.

[Открыть онлайн-демо →](https://video.lichuanyang.top/ru/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/ru/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top