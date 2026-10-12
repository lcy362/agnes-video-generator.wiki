> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# 让 AI Agent 来操作本项目

从"让 Agent 读懂项目"到"一套技能装进所有 Agent"，三档由浅入深

本项目自带一份为 AI 编程助手写的 AGENTS.md：Agent 读完这一份文档，就能把项目装好、把片子做出来、把失败查清楚。想让 Agent 省掉"现学"这一步，可以再装上伴随技能库；如果你在多个 Agent 之间切换，还有第三档。

> 📖 **Official page:** [让 AI Agent 来操作本项目](https://video.lichuanyang.top/zh/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/zh/guides/agent-skills

## 三档接入方式

### 1. 第一档：把 Agent 指向本仓库

仓库自带 AGENTS.md，包含环境要求、四层部署验证清单与共享约定（日志前缀、重试模型、i18n 规范）。clone 之后，把下面这句话交给你的 Agent。

> 阅读这个项目的 AGENTS.md，安装依赖，配置 API Key，然后启动服务。

> 跑一下部署验证检查。

限制：AGENTS.md 住在仓库里，Agent 必须能读到仓库才能用；它同时讲"改项目"与"操作项目"。

### 2. 第二档：装上伴随技能库

技能库把日常操作打包成三个现成技能，Agent 不必先把这个项目摸一遍。它们只有文档与小脚本——不含服务代码，也不经手任何密钥。

**三个技能**

- 使用：部署、选模式、提交并观察任务、在手动模式检查点改产物
- 排障：查清一次失败的真正原因，并判断它值不值得修
- 贡献：改本项目的代码，并让 PR 通过 CI

**推荐：用 flint 安装**

flint 是本地优先的开源技能管理器：把技能集中在一处，一次登记即可投放到任意 Agent 与项目目录。它只认本地源、不会替你 clone，所以要登记的就是上面 clone 下来的那个目录。开源免费，欢迎 Star。

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory
```

**或者：手动拷贝（不用 flint）**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

同一套技能就是普通目录，拷进项目的 .agents/skills/ 即可（任何读该目录的 Agent 都能用）。代价是每个项目、每上一个新 Agent 都要再来一次。

**装好之后这样交代**

- 我的任务失败了——查清原因，并告诉我值不值得修。
- 创意视频出来是无声的。我要旁白和字幕——配好并跑一遍。
- 拿我已完成的那个任务，优化分镜提示词，然后只重跑受影响的部分。

- [技能库仓库](https://github.com/lcy362/agnes-video-generator-skills)
- [完整说明（仓库文档）](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### 3. 第三档：一套技能，所有 Agent

在多个 Agent 之间切换时，把技能库在 flint（本地优先的技能管理器）里登记一次：它会通过 symlink 或复制，把技能投放到你用到的每个 Agent 目录与项目目录。完全本地运行——无云端、无账号、无上报。

- [Flint](https://github.com/lcy362/flint)

## Agent 最能帮上忙的地方：手动模式

手动模式会在检查点暂停流水线：Agent 读任务产物清单、就地改文件、预演哪些下游步骤会重跑，再确认继续。于是"润色旁白""修字幕"变成一次交代。

- [手动模式指南](https://video.lichuanyang.top/zh/guides/manual-mode)

## 三者边界

- AGENTS.md —— 用于修改本项目的代码
- 伴随技能库 —— 用于操作本项目
- 本页 —— 两者之上的权威说明

## 现在就开始

不用 Agent 也一样能用：网页版 Studio 零安装，自托管版本功能最全。

- [自托管部署](https://video.lichuanyang.top/zh/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/zh/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/zh/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top