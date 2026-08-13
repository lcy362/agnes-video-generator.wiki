> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# 免费获取 Agnes AI API Key 完整教程

Agnes Video Generator 的所有 AI 能力都由免费的 Agnes API 提供。3 分钟注册拿到 Key，三种方式配置，零成本开始 AI 视频创作。

> 📖 **Official page:** [免费获取 Agnes AI API Key 完整教程](https://video.lichuanyang.top/zh/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/zh/guides/api-key

## 获取步骤

1. **打开注册页面**

访问 platform.agnes-ai.com，用邮箱注册即可，完全免费、无需信用卡。
2. **进入密钥管理**

登录后在控制台找到「API Key」或「密钥管理」入口。
3. **创建并复制 Key**

点击创建，复制你的 API Key——一串很长的字母和数字，注意妥善保存。
4. **开始免费使用**

把 Key 粘贴进 Web UI 或配置到环境变量，即可无限次免费生成视频。（每分钟最多 16 次 API 请求）

## 三种配置方式

任选一种即可，新手推荐方式 1。

### 方式 1：Web UI 粘贴（推荐新手）

服务启动后打开 http://localhost:8765，在页面顶部输入框粘贴 Key 并保存，立即生效。


### 方式 2：环境变量 AGNES_API_KEY

适合 Docker 与服务端部署，Key 不落盘到界面。

```bash
export AGNES_API_KEY="your-api-key"
# 或启动命令前带上：
AGNES_API_KEY=你的key ./start.sh
```

### 方式 3：通过 API 设置

等同于在 Web UI 中填写，适合脚本化配置。

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## 如何验证配置成功

- 保存后直接开始生成视频即可；如果 Key 错误，生成时会返回 401 错误。
- 粘贴时注意不要多复制空格，空格会导致鉴权失败。

## 拿到 Key 后可以在哪里用

- 官网在线 Demo（免安装，填 Key 即用）
- 本地部署的 Agnes Video Generator（见自托管部署教程）
- 网页版 Studio（浏览器内拼接成片）
- 直接调用 Agnes API（见 API 文档与调用指南）

## 3 分钟搞定，立即开始创作

拿到 Key 后，最快的体验方式是官网在线 Demo——无需安装任何软件。

[打开在线 Demo →](https://video.lichuanyang.top/zh/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/zh/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top