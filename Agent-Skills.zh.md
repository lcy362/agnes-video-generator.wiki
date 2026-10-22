> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# 让 AI Agent 来操作本项目

装一个 skill，之后对 Agent 说结果就行

这个 skill 是独立的——它自己装服务、自己出片、自己查故障，本项目只是它驱动的引擎。你不必 clone 本仓库，也不用记任何命令。

> 📖 **Official page:** [让 AI Agent 来操作本项目](https://video.lichuanyang.top/zh/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/zh/guides/agent-skills

## 它做什么：一条闭环

- 安装：探测环境，征得同意后把服务装进 `~/.agnes-video`，启动并验证
- 创作：按需求选流水线，安全地拿到 API Key，提交任务并汇报进度
- 交付：把成片复制到输出目录，报告路径、时长与分辨率
- 排查：失败时收集证据，判定是配置、上游容量还是真正的缺陷
- 修复：你同意后为小缺陷改代码，跑完自检并提交 PR

## 安装：两行命令

**推荐：用 flint 安装**

flint 是本地优先的开源技能管理器：一次登记即可把这个 skill 投放到任意 Agent 与项目目录。它只认本地源、不会替你 clone，所以要登记的就是上面 clone 下来的那个目录。开源免费，欢迎 Star。

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**Agent 会自己装服务**

skill 会按需安装并启动服务，不必先 clone 本仓库。运行时、配置与成片都放在同一个数据目录，下次使用不会再装任何东西。

**或者：手动拷贝（不用 flint）**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

同一个 skill 就是普通目录，拷进项目的 .agents/skills/ 即可（任何读该目录的 Agent 都能用）。代价是每个项目、每上一个新 Agent 都要再来一次。

## 装好之后这样交代

- 我的任务失败了——查清原因，并告诉我值不值得修。
- 创意视频出来是无声的。我要旁白和字幕——配好并跑一遍。
- 拿我已完成的那个任务，优化分镜提示词，然后只重跑受影响的部分。

- [技能库仓库](https://github.com/lcy362/agnes-video-generator-skills)
- [完整说明（仓库文档）](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## Agent 最能帮上忙的地方：手动模式

手动模式会在检查点暂停流水线：Agent 读任务产物清单、就地改文件、预演哪些下游步骤会重跑，再确认继续。于是"润色旁白""修字幕"变成一次交代。

- [手动模式指南](https://video.lichuanyang.top/zh/guides/manual-mode)

## 现在就开始

不用 Agent 也一样能用：网页版 Studio 零安装，自托管版本功能最全。

- [自托管部署](https://video.lichuanyang.top/zh/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/zh/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/zh/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top