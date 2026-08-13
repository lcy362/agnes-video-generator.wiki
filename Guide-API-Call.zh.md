> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fa)

> ⚠️ **此页面已迁移。官网现已将该内容移至：** [Agnes 模型 API 调用指南](https://video.lichuanyang.top/zh/api-docs)。对应 wiki 页面：[[API-Docs.zh]]。
> 🔗 **New official page:** https://video.lichuanyang.top/zh/api-docs

# Agnes 模型 API 调用指南

直接用 HTTP 调用 Agnes 视频模型——无需任何第三方工具，含完整 Python 代码示例

## 前置条件

在开始调用 API 之前，你需要：

- 一个有效的 Agnes API Key（从 Agnes Cloud Platform 获取）
- 基础的 HTTP 请求知识（本文以 Python 为例，任意语言均可）

## API 端点

认证方式 — 所有 API 请求需在 Header 中携带 Bearer Token 认证：

## 请求体

发送 POST 请求，JSON body 中包含以下参数：

| 参数名 | 类型 | 必需 | 说明 |
| --- | --- | --- | --- |
| string | string | 是 | 视频描述文本（中英文均可），建议 20-200 字 |
| number | string | 否 | 视频时长（秒），默认 5，范围 3-30 |
| string | string | 否 | 分辨率：720p / 1080p，默认 1080p |
| string | string | 否 | 视频风格：cinematic / anime / realistic / abstract |
| boolean | string | 否 | 是否生成 AI 旁白配音，默认 false |
| string | string | 否 | 旁白语言：zh / en / ja / ko 等，需 narration=true |
| boolean | string | 否 | 是否生成字幕，默认 false |

## Python 完整示例

以下是一个完整的 Python 示例——提交任务、轮询状态、获取视频：

不想手写代码？ — 以上所有 API 调用——认证、参数组装、状态轮询、错误重试——Agnes Video Generator 都已经替你封装好了。你只需要打开浏览器，输入文字，一键生成视频。它是使用 Agnes 视频模型的最简单方式。

## Official Resources

- Official page: https://video.lichuanyang.top/zh/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top