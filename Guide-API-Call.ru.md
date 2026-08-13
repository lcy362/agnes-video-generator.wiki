> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fa)

> ⚠️ **Эта страница перемещена. Официальный сайт теперь публикует этот контент здесь:** [Руководство по API модели Agnes](https://video.lichuanyang.top/ru/api-docs)。对应 wiki 页面：[[API-Docs.ru]]。
> 🔗 **New official page:** https://video.lichuanyang.top/ru/api-docs

# Руководство по API модели Agnes

Без сторонних инструментов — прямой вызов видеомодели Agnes через HTTP, с полными примерами на Python

## Предварительные требования

Перед вызовом API вам потребуется:

- Действующий Agnes API Key (получить на Agnes Cloud Platform)
- Базовые знания HTTP-запросов (примеры на Python, работает на любом языке)

## Конечная точка API

Аутентификация — Все API-запросы требуют Bearer Token аутентификации в заголовке:

## Тело запроса

Отправьте POST-запрос со следующими JSON-параметрами:

| Параметр | Тип | Обязательный | Описание |
| --- | --- | --- | --- |
| string | string | Да | Текст описания видео (английский или китайский), рекомендуется 20-200 символов |
| number | string | Нет | Длительность видео в секундах, по умолчанию 5, диапазон 3-30 |
| string | string | Нет | Разрешение: 720p / 1080p, по умолчанию 1080p |
| string | string | Нет | Стиль видео: cinematic / anime / realistic / abstract |
| boolean | string | Нет | Генерировать AI-озвучку, по умолчанию false |
| string | string | Нет | Язык озвучки: zh / en / ja / ko и др., требуется narration=true |
| boolean | string | Нет | Генерировать субтитры, по умолчанию false |

## Полный пример на Python

Полный пример на Python — отправка задачи, опрос статуса, получение видео:

Не хотите писать код? — Все вышеперечисленные API-вызовы — аутентификация, сборка параметров, опрос статуса, повторные попытки при ошибках — уже реализованы в Agnes Video Generator. Просто откройте браузер, введите идею и создайте видео одним кликом. Это самый простой способ использования видеомодели Agnes.

## Official Resources

- Official page: https://video.lichuanyang.top/ru/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top