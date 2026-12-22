> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# 免费获取 Agnes AI API Key 完整教程

本站所有 AI 能力都由免费的 Agnes API 提供。3 分钟注册拿到 Key；用本站网页版只需粘贴一次，只有自托管部署才需要改配置。

> 📖 **Official page:** [免费获取 Agnes AI API Key 完整教程](https://video.lichuanyang.top/zh/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/zh/guides/api-key

## 第一步（通用）：注册并拿到免费 Key

1. **打开注册页面**

访问 platform.agnes-ai.com，用邮箱注册即可，完全免费、无需信用卡。
2. **进入密钥管理**

登录后在控制台找到「API Key」或「密钥管理」入口。
3. **创建并复制 Key**

点击创建，复制你的 API Key——一串很长的字母和数字，注意妥善保存，页面关闭后可能不再完整显示。
4. **复制好，先别关页面**

Key 已经复制到剪贴板。接下来按你的用法二选一：用本站网页版看下面 A，自己部署看 B。

## 三种配置方式（仅自托管）

任选一种即可。注意这些地址都是你本地服务（默认 localhost:8765）的地址，不是本站。

### 方式 1：本地 Web UI 粘贴

启动本地服务后打开 http://localhost:8765，在页面顶部的输入框粘贴 Key 并保存，立即生效。


### 方式 2：环境变量 AGNES_API_KEY

适合 Docker 与服务端部署，Key 不落盘到界面。

```bash
export AGNES_API_KEY="your-api-key"
# 或启动命令前带上：
AGNES_API_KEY=你的key ./start.sh
```

### 方式 3：调用本地接口设置

等同于在本地 Web UI 中填写，适合脚本化配置。

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## 怎么确认 Key 已经生效

- 网页版：保存后面板标题旁会出现绿色「已保存」，直接点生成即可。
- 自托管：启动本地服务后生成一次；返回 401 说明 Key 填错或环境变量没生效。
- 粘贴时注意不要多复制空格，多一个空格就会鉴权失败。

## 这个 Key 还能用在哪

- 本站网页版：在线创作台与 Studio（免安装，Key 只存在你的浏览器）
- 自托管 / 本地部署：同一个 Key 也能给本地服务用，见自托管部署教程
- 直接调用 Agnes API：见 API 文档与调用说明

## 3 分钟搞定，立即开始创作

拿到 Key 后，最快的体验方式是本站在线创作台——无需安装任何软件。

[网页版](https://video.lichuanyang.top/zh/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/zh/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top