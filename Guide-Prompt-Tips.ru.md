> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fa)

# Как писать промпты в пяти режимах

Текст в видео, креативное длинное видео, рукописное видео, поэтическое видео и цифровой ведущий — у каждого свой подход

Прежде чем писать подсказки, подумайте, какой режим вы хотите использовать: видео Винсента (описание в одном сегменте, также можно заблокировать основную часть со ссылкой на изображение), творческое длинное видео (сюжетная линия + список сцен), длинное видео рукописи (автоматически разбивается вся рукопись), поэтическое видео (разбивается оригинальное стихотворение за предложением, чтобы создать изображение) или цифровая трансляция населения (ссылка на изображение + устная трансляция рукописи, дубляж и субтитры генерируются автоматически, см. «Повествование и субтитры»). Каждый из пяти способов написания имеет свой акцент, поэтому мы разберем их один за другим ниже. Все режимы подпадают под один и тот же набор ограничений: около 16 запросов/мин, до 720p, до 20 секунд на одном объективе.

> 📖 **Official page:** [Как писать промпты в пяти режимах](https://video.lichuanyang.top/ru/guides/prompt-tips)
> 🔗 **原文链接：** https://video.lichuanyang.top/ru/guides/prompt-tips

## Пять режимов, пять подходов

Фокус промпта меняется в зависимости от режима.

| Mode | What to write | Try an example |
| --- | --- | --- |
| Текст в видео (один абзац) | Опишите сцену в одном абзаце: объект, действие, окружение, свет. Пишите как закадровый текст. Чтобы закрепить объект, приложите референс-изображение (изображение в видео). | Пример: простое видео из текста |
| Креативное длинное видео (мульти-кадр) | Одна строка истории + список сцен: время, место, персонаж, действие, атмосфера. Модель генерирует каждую сцену и соединяет их. | Пример: креативное длинное видео |
| Рукописное видео (длинное) | Вставьте целую статью или рукопись: ИИ делит её по времени чтения, генерирует изображение для каждой части, затем добавляет единый голос и субтитры и собирает всё воедино. Подходит для объяснений и учебных материалов. | Пример: рукописное видео |
| Поэтическое видео | Введите стихотворение, ИИ делит его по строкам: исходная строка читается и субтитрируется, изображения создаются по смыслу каждой строки и собираются в атмосферный короткометражный фильм. Идеально для классической поэзии и анимации настроения. | Пример: поэтическое видео |
| Цифровой представитель | Референс-лицо + текст для чтения. Голос и субтитры автоматические. Подходит для новостей и объяснений. | Пример: представитель |

## Общие советы по написанию

**Пишите конкретно**

Превращайте абстрактные слова в конкретную картину. Не просто «красивая», а женщина в красном платье, кружащаяся на мокрой от дождя сцене.

**Одна фраза — одна сцена**

Разделяйте сцену и ритм точками и запятыми. Одно действие на фразу. Не смешивайте три события в одну фразу.

**Указывайте свет и угол**

Назовите источник света, контраст, глубину и угол съёмки. Правильный свет сразу повышает качество.

**Задайте стиль в первой строке**

В первой строке определите стиль всего видео: неоновый киберпанк, акварель. Тогда остальные сцены будут согласованы.

## Частые ошибки

- **Много сцен в одном промте** — Взрыв, погоня и любовь в одной фразе: модель выбирает случайную и результат ломается. Пишите по одной сцене за раз.
- **Только прилагательные** — «Красивый, отличный» — это комментарий, а не команда. Переведите в свет, композицию, действие и кадр.
- **Забыть про объект** — Если лицо меняется в каждой сцене, объект не закреплён. Используйте референс-изображение.

## Попробуйте в демо

Напишите одну строку по советам и вставьте её в демо. Бесплатно.

- [Открыть демо →](https://video.lichuanyang.top/ru/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/ru/guides/prompt-tips
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top