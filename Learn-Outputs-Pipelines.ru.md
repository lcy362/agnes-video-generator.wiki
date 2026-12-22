> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Outputs-Pipelines.fa)

# Что умеет ИИ-видео? Семь типов результатов и полные пайплайны

AI-видео — это не только «оживление картинок» — от коротких драм до цифровых людей, семь типов результатов с разными инструментами и пайплайнами.

**Типы результатов AI-видео** делятся на семь категорий: короткие драмы, шаблонные видео, корпоративные ролики, поэтические анимации, товарные видео, трансляции цифровых людей, образовательные анимации.

> 📝 **Примечание автора: ** Подбор инструментов и пайплайнов — из практики автора Agnes Video Generator.

> 📖 **Official page:** [Что умеет ИИ-видео? Семь типов результатов и полные пайплайны](https://video.lichuanyang.top/ru/learn/outputs-pipelines)
> 🔗 **原文链接：** https://video.lichuanyang.top/ru/learn/outputs-pipelines

## 1. Семь типов результатов

| Тип | Инструменты | Пайплайн | Ключевые моменты |
| --- | --- | --- | --- |
| Короткие драмы | Промышленные (Kling/Seedance/Sora), открытые + ComfyUI | Текст-в-видео → Сегменты → Монтаж → Озвучка → Фильм | Нужна согласованность |
| Шаблонные видео | Seedance/Kling, ReCamMaster, CosmicMan | Шаблон → Загрузка → Генерация → Публикация | Шаблонный движок |
| Корпоративные ролики | Промышленные (Kling/Sora), Agnes для кадров | Сценарий → Генерация → Озвучка → Монтаж | Качество важнее скорости |
| Поэтические анимации | Agnes для природы; открытые для арт | Поэзия → Покадровая генерация → AE/CapCut → Фильм | Независимые кадры |
| Товарные видео | Промышленные + Agnes; Wan2.1 | Фото → Изображение-в-видео → Субтитры → BGM | 5–15 сек |
| Цифровой человек | HeyGen/Synthesia/D-ID | Сценарий → Аватар → Генерация → B-roll | У Agnes Video Generator есть встроенный режим цифрового ведущего (один аватар); для нескольких аватаров нужны внешние платформы |
| Образовательные | Seedance/Kling + открытые | Сценарий → Анимация → Озвучка → Субтитры | Смешанные кадры |

## 2. Универсальный пайплайн: 11 этапов

Любое AI-видео проходит 11 этапов. Различия — в акцентах.

① Требования → → ② Сценарий → → ③ Стиль → → ④ Материалы → → ⑤ Генерация → → ⑥ Улучшение → → ⑦ Озвучка → → ⑧ BGM → → ⑨ Монтаж → → ⑩ Субтитры → → ⑪ Экспорт

## 3. Тип × Инструмент × Пайплайн

- **Короткие драмы** — Нужна согласованность. Промышленные платформы + открытые модели. Agnes для отдельных кадров.
- **Шаблонные видео** — Зависит от шаблонных движков. Agnes не подходит.
- **Корпоративные ролики** — Качество важнее скорости. Промышленные + Agnes для кадров.
- **Поэтические анимации** — Каждый кадр независим — сила Agnes. Природа и арт-визуалы.
- **Товарные видео** — 5–15 сек. Agnes оживляет фото товаров.
- **Цифровой человек** — Agnes Video Generator включает режим «Цифровой ведущий»: одно изображение аватара превращается в говорящее видео (изображение → циклическая генерация видео → озвучка TTS → субтитры). Для нескольких аватаров или библиотек движений используйте HeyGen/Synthesia/D-ID.
- **Образовательные анимации** — Смешанные кадры. Анимации по точкам знаний.

## 4. Лучшие типы для Agnes

Итог: Agnes Video Generator лучше всего подходит для **промо-кадров, поэзии, товаров, одиночных кадров драм и цифрового ведущего** — отдельные кадры, один аватар, до ~4–12 сек. Яркий аниме-стиль и согласованность нескольких персонажей требуют внешних инструментов.

## 5. Часто задаваемые вопросы

**Что может AI-видео?**

Семь категорий: драмы, шаблоны, промо, поэзия, товары, цифровые люди, образование.

**Какие типы результатов?**

Драмы, шаблоны, промо, поэзия, товары, цифровые люди, образование.

**Этапы создания?**

11 этапов: требования → сценарий → стиль → материалы → генерация → улучшение → озвучка → BGM → монтаж → субтитры → экспорт.

**Можно без редактора?**

Редактор — downstream, AI-инструменты — upstream. Короткие видео можно создавать напрямую.

**Подходит новичкам?**

Да. Agnes Video Generator — три шага до первого видео.

**Что может Agnes?**

Промо-кадры, поэзия, товары, кадры драм — до 10 сек, без согласованности.

## Что дальше?

- Не читали часть 1? [Полный гид по инструментам →](https://video.lichuanyang.top/ru/learn/tools)
- Затраты? Часть ③ [Раскрытие затрат →](https://video.lichuanyang.top/ru/learn/cost-control)
- Готовы? [Создайте видео бесплатно →](https://video.lichuanyang.top/ru/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/ru/learn/outputs-pipelines
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top