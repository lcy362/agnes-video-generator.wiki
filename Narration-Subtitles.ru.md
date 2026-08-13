> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fa)

# Озвучка и субтитры: как добавить голос в видео на базе ИИ

Режим диктора даёт встроенный TTS-голос и синхронизацию губ; обычная генерация видео из текста требует добавлять озвучку и субтитры самостоятельно.

Частый вопрос на старте: идут ли видео, созданные ИИ, с автоматической озвучкой? Нужно ли добавлять субтитры самому? Ответ зависит от режима генерации. Режим диктора создаёт голос и синхронизацию губ автоматически внутри модели. А обычная генерация видео из текста выдаёт только картинку — ни озвучки, ни субтитров. Этот гид объясняет оба случая и то, где добавлять субтитры.

> 📖 **Official page:** [Озвучка и субтитры: как добавить голос в видео на базе ИИ](https://video.lichuanyang.top/ru/guides/narration-subtitles)
> 🔗 **原文链接：** https://video.lichuanyang.top/ru/guides/narration-subtitles

## Режим диктора: одного референсного изображения достаточно для озвученного видео

Режиму диктора нужно лишь одно референсное изображение цифрового человека, чтобы создать видео, где один человек говорит. Озвучка генерируется автоматически встроенным TTS, а синхронизация губ обрабатывается внутри модели — никакой дополнительной записи или ручной подгонки. Учтите: многофигурные сцены и расширенные библиотеки движений доступны на внешних платформах вроде HeyGen, Synthesia или D-ID и не входят в режим диктора здесь.

> 💡 Совет: одного изображения диктора и встроенного TTS достаточно — дополнительные голосовые инструменты не нужны.

## Обычная генерация из текста: без озвучки по умолчанию

Если вы просто превращаете текстовый запрос в видео и в кадре никто не говорит, результат не содержит ни автоматического голоса, ни субтитров. Вы получаете только чистую картинку и сами занимаетесь озвучкой и субтитрами в редакторе. Также учтите ограничения генерации: до 15–20 секунд на ролик, разрешение 720p и лимит 16 запросов в минуту.

## Как добавить субтитры?

В обычных роликах из текста субтитров нет: добавьте их после экспорта в редакторе вроде CapCut, Premiere или аналогичном. Если нужны встроенные субтитры, переключитесь на режим диктора — видео из этого режима идут с субтитрами, синхронизированными с озвучкой.

## Попробуйте в демо

И онлайн-демо, и Studio дают вход в режим диктора, а /api-docs открывает полный API. Сгенерируйте озвученное видео диктора из одного изображения прямо сейчас.

- [Попробовать демо](https://video.lichuanyang.top/ru/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/ru/guides/narration-subtitles
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top