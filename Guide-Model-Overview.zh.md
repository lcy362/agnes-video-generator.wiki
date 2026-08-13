> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.fa)

> ⚠️ **此页面已迁移。官网现已将该内容移至：** [Agnes AI 视频模型概述](https://video.lichuanyang.top/zh/api-docs)。对应 wiki 页面：[[API-Docs.zh]]。
> 🔗 **New official page:** https://video.lichuanyang.top/zh/api-docs

# Agnes AI 视频模型概述

把 Agnes 视频模型的能力一次看全：从核心功能到版本演进，这一篇就够了

## Agnes 是什么？

Agnes 是一系列免费开放的视频生成 AI 模型，支持文生视频（Text-to-Video）、图生视频（Image-to-Video）等多种模式。模型在云端推理，用户不用高性能显卡也能拿到专业级的 AI 视频。Agnes 由开源社区驱动、持续迭代，从 v1 的基础文生视频，到 v3 的复杂场景叙事和多语言旁白，能力边界一直在往外扩。

## 核心能力

- **文生视频（Text-to-Video）** — 输入一段文字描述，模型自动生成对应场景的视频。支持中英文 prompt，可控制时长（3-30 秒）、分辨率（720p-1080p）、风格（写实/动漫/电影等）。
- **图生视频（Image-to-Video）** — 上传一张图片作为起始帧，模型基于图片内容和风格延续生成视频。适合需要精确控制首帧画面的场景，如产品展示、Logo 动画。
- **AI 旁白配音（TTS Narration）** — 自动为生成的视频合成多语言旁白配音，支持中、英、日、韩等 22+ 语言。音色自然流畅，无需额外费用。
- **自动字幕（Auto Subtitles）** — 根据旁白语言自动生成时间轴对齐的字幕。支持自定义字幕样式和位置，可直接导出 SRT 格式。

## 模型版本

| 版本 | 发布时间 | 核心改进 | 状态 |
| --- | --- | --- | --- |
| Agnes v1 | 2024 Q1 | 基础文生视频，3-10 秒，固定风格 | 已归档 |
| Agnes v2 | 2024 Q3 | 新增图生视频、多风格支持、分辨率可选 | 可用 |
| Agnes v3 | 2025 Q1 | 复杂场景叙事、多语言旁白、自动字幕、时长扩展至 30 秒 | 推荐使用 |

## 如何接入

你有三种方式调用 Agnes 模型：

- 直接调用 REST API —— 最灵活，适合开发者集成到自己的应用中
- 使用开源工具 Agnes Video Generator —— 零代码图形化界面，一键生成
- 通过 Agnes Cloud Platform —— 在线 Web 界面，注册即用

## Official Resources

- Official page: https://video.lichuanyang.top/zh/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top