> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fa)

# 自托管部署教程 — 4 种方式免费运行 AI 视频生成器

把 Agnes Video Generator 跑在自己的电脑或服务器上：手动、Docker、npm 或 AI Agent，任选一种，全程免费、无 GPU 要求。

> 📖 **Official page:** [自托管部署教程 — 4 种方式免费运行 AI 视频生成器](https://video.lichuanyang.top/zh/guides/self-hosting)
> 🔗 **原文链接：** https://video.lichuanyang.top/zh/guides/self-hosting

## 环境要求

部署前确认本机满足以下条件（选择 Docker 方式可跳过，镜像已内置全部依赖）：

- Python 3.10+（手动与 npm 方式必需）
- ffmpeg（仅手动方式需要；Docker 与 npm 已内置）
- Node.js 18+（仅 npm 方式需要）
- Git（用于克隆仓库）
- 无需 GPU、无需大内存——所有 AI 计算在云端完成，普通笔记本即可

## 四种部署方式

任选其一即可启动服务，浏览器打开 http://localhost:8765 使用。

### 方式 A：手动部署（start.sh）

最传统的方式，适合想了解每一步发生了什么的人。

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
./start.sh
```

脚本会自动创建虚拟环境、安装依赖并打开浏览器。也可以手动启动：python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python server.py

### 方式 B：Docker 部署

无需安装 Python 和 ffmpeg，一条命令启动；镜像同时推送 GHCR 与 Docker Hub，支持 linux/amd64 与 linux/arm64。

```bash
docker run -d -p 8765:8765 \
  -e AGNES_API_KEY=<你的key> \
  -v ~/agnes-data/working:/app/.working_dir \
  -v ~/agnes-data/config:/app/.agnes_config \
  ghcr.io/lcy362/free-short-video:latest
```

Docker Hub 用户将镜像名换为 lcy362/free-short-video:latest。务必挂载两个数据目录，否则容器重建后视频与设置会丢失。PowerShell 下 \ 换行符需换成反引号 `。

### 方式 C：npm 部署（CLI）

一条命令启动整个服务——无需克隆代码、无需手动建环境，ffmpeg 自动内置。

```bash
npx free-short-video
# 或全局安装后运行：free-short-video（简写别名：fsv）
AGNES_API_KEY=<你的key> npx free-short-video
```

可用参数：--port <n> 指定端口、--host 0.0.0.0 允许局域网访问、--no-open 不自动打开浏览器。首次运行会自动创建虚拟环境并安装依赖。

### 方式 D：AI Agent 辅助部署

项目专为 AI 编程助手设计，把部署交给 Agent 自动完成。

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
# 然后对你的 AI Agent 说：
"阅读这个项目的 AGENTS.md，安装依赖，配置 API Key，然后启动服务。"
```

项目内置 AGENTS.md 部署指引与四层验证清单，Agent 会逐项检查并汇报结果。

## 部署成功标志

- 浏览器自动打开（或手动访问）http://localhost:8765，看到 Agnes Video Generator 界面即成功
- 在页面顶部粘贴你的免费 API Key 后即可开始生成
- 生成耗时参考：简单视频约 1-3 分钟，创意长视频（5 场景）约 10-20 分钟

## 使用要点

- 断点续传：服务中断后重新启动，在任务列表中找到未完成任务点击「续传」即可从断点恢复
- 输出目录：所有任务产物存放在 .working_dir/{时间戳}_{task_id}/，final_video.mp4 为最终视频（含旁白与字幕）
- 端口占用：端口 8765 被占用时，macOS/Linux 执行 lsof -ti:8765 | xargs kill，Windows 用 netstat -ano | findstr :8765 查 PID 后 taskkill
- 有每分钟 16 次的 API 调用限制——这是为免费而做的限速，不是你的电脑慢

## 不想安装？

打开官网即可在线免费体验，无需任何安装。

[在线体验 →](https://video.lichuanyang.top)

## Official Resources

- Official page: https://video.lichuanyang.top/zh/guides/self-hosting
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top