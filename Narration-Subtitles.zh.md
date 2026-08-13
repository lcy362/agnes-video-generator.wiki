> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fa)

# 旁白与字幕：如何给 AI 视频加配音

数字人口播自带 TTS 配音与口型同步，普通文生视频则需要后期自行添加旁白与字幕。

很多刚上手的朋友会问：AI 生成的视频自带配音吗？字幕要自己加吗？答案取决于你用的是哪种生成模式。数字人口播模式会由模型内部直接生成配音与口型同步；而普通文字生成视频只有画面，没有旁白、也没有字幕。这篇指南把两种情况讲清楚，并告诉你字幕该在哪里加。

> 📖 **Official page:** [旁白与字幕：如何给 AI 视频加配音](https://video.lichuanyang.top/zh/guides/narration-subtitles)
> 🔗 **原文链接：** https://video.lichuanyang.top/zh/guides/narration-subtitles

## 数字人口播模式：一张形象图就能出带配音的口播视频

数字人口播模式只需提供一张数字人形象参考图，模型即可产出单人说话的口播视频。配音由内置 TTS 自动生成，口型同步也由模型内部完成，不需要你额外配音或手动对齐。需要说明的是：多人场景、复杂的动作库等功能需要在 HeyGen、Synthesia、D-ID 这类外部平台上实现，本网站的人像模式暂不包含。

> 💡 提示：使用单张数字人形象 + 内置 TTS 即可，无需额外配音工具。

## 普通文生视频：默认没有旁白

如果你只是用文字生成一段视频，画面里没有人讲话，那么默认不会自动生成配音，也不会自带字幕。这类视频只输出纯画面，后续的配音和字幕需要你自己在剪辑软件里完成。另外要注意生成限制：单段视频最长 20 秒、分辨率 720p、接口限速 16 次/分钟。

## 字幕怎么加？

普通文生视频没有字幕：导出后请用剪辑工具（如剪映、Premiere、CapCut）把字幕烧录到画面上。如果想要自带字幕，可以改用数字人口播模式——该模式生成的视频会同步输出与配音对齐的字幕。

## 去 Demo 里试一下

在线 Demo 与 Studio 都提供了数字人口播入口，/api-docs 也开放了完整 API。你可以直接用一张形象图生成一段带配音的口播视频。

- [前往 Demo 体验](https://video.lichuanyang.top/zh/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/zh/guides/narration-subtitles
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top