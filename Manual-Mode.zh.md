> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fa)

# 手动模式使用说明

在视频生成的检查点暂停，确认或修改产物后再继续——自动随性生成，手动精准出片。

Agnes Video Generator 新增了手动模式：默认的自动模式一次跑完整个流水线，适合「给个思路随性生成」；手动模式则会在你选择的检查点暂停，让你确认、修改或重新生成中间产物后再继续，适合有明确输出预期的创作，还能借助更强的外部 AI 或其他工具强化输出效果。

> 📖 **Official page:** [手动模式使用说明](https://video.lichuanyang.top/zh/guides/manual-mode)
> 🔗 **原文链接：** https://video.lichuanyang.top/zh/guides/manual-mode

## 自动模式 vs 手动模式

两种模式共用同一套流水线，区别只在要不要中途停下来检查：

### 自动模式 — vibe video generating

输入创意后一次跑完整个流水线：分镜 → 参考图 → 视频 → 配音 → 字幕 → 成片，全程无需干预。

- 适合提供思路、随性生成（vibe video generating）
- 零操作成本，一键出片
- 结果有一定随机性，适合探索创意

### 手动模式 — precise output

在检查点暂停，确认或修改每个阶段的产物后再继续。可以微调分镜、润色旁白、修正字幕、精修片段，甚至把产物交给更强的外部 AI 或工具处理后回填。

- 适合有明确输出预期的成片
- 每个环节都可预览、可修改、可重新生成
- 可配合更强的外部 AI / ffmpeg / PIL 等工具

## 手动模式在哪里暂停

暂停点按任务类型不同：创意长视频（creative）支持细粒度暂停点——每个有产物的环节都可暂停；稿件、诗词、数字人等其余类型使用常规暂停点。创建任务时可勾选要暂停的点：

### 细粒度暂停点（创意长视频）

- **图片分析 image_analysis** — 分析参考图与尾帧图
- **故事 story** — 生成故事剧情
- **脚本 script** — 生成分镜脚本与旁白
- **角色参考图 character_ref** — 生成角色参考图
- **尾帧提示词 end_frame_prompts** — 生成每个场景的尾帧提示词
- **尾帧图 end_frame_gen** — 预生成尾帧图
- **视频片段 videos** — 预览并精修每个场景的视频片段
- **配音 audio** — 试听配音，可先润色旁白再重新合成
- **字幕 subtitle** — 检查字幕时间轴与断句
- **合成 final** — 确认最终合成的成片

### 常规暂停点（稿件 / 诗词 / 数字人）

- **分镜 scenes** — 确认或优化分镜脚本、画面描述与旁白文本
- **参考图 references** — 检查角色参考图（数字人主播）
- **视频片段 videos** — 预览并精修每个场景的视频片段
- **配音 audio** — 试听配音，可先润色旁白再重新合成
- **字幕 subtitle** — 检查字幕时间轴与断句
- **合成 final** — 确认最终合成的成片

## 四种产物处理方式

每个检查点暂停后，可以任选一种方式处理当前产物：

- **🤖 AI 帮我改** — 输入修改要求（如「第二幕更电影感」），系统调用模型直接修改，查看 diff 后应用。
- **✏️ 我自己改** — 复制产物路径，在本地直接编辑（JSON / 字幕 / 图片 / 视频），改完点「已修改，继续」。
- **🤝 外部 Agent** — 复制协作提示词，交给更强的本地 Agent（如 TraeCode / CodeBuddy CLI）处理，回填后继续。
- **💻 在线编辑** — 在网页弹窗内直接编辑文本类产物（分镜 / 旁白 / 字幕），可随时与原内容对比，保存后继续。

## 只重跑受影响的步骤

修改产物后，系统按产物级依赖图精准重跑：改旁白 → 只重跑配音/字幕/成片；改画面描述 → 只重跑参考图/视频/成片。不受影响的产物原样保留，不浪费。

## 运行中可随时切换

自动任务运行中可一键切为手动（在下一个安全点暂停）；手动任务暂停中可切回自动（清空暂停点立即跑完）。

## 怎么选：自动还是手动？

没有标准答案，只有适合与否：

- 想快速出片、探索灵感 → 自动模式，随性生成
- 有明确画面/风格/口播预期 → 手动模式，逐环节微调产物
- 想让成片超出模型默认水平 → 手动模式 + 更强的外部 AI 或工具

## 默认暂停点

创建任务时按任务类型自动预填默认暂停点（可增删，未勾选的自动通过）：

- 创意长视频：故事、脚本、角色参考图、视频片段、字幕
- 稿件 / 诗词：分镜、视频片段、字幕
- 数字人主播：分镜、视频片段

## 不支持手动模式的场景

文生视频（单段）与简单图片类型不支持手动模式（仅完成后展示产物清单）。

## 复用你自己的 Skills

你在手动模式里工作得越多，提示词、脚本与流程就越容易重复。把它们封装成可复用的 Skills，让你自己的处理流程和习惯能带到任何 AI Agent 或工具上。

Flint —— 作者创作的本地优先开源 AI Skills 管理器 —— 通过 symlink/复制，把 Skills 集中归档、打标、去重并部署到任意 Agent 或项目目录。文件属于你，绝不被锁定。

- [在 GitHub 上了解 Flint](https://github.com/lcy362/flint)

## 开始创作

在线 Demo 使用自动模式；手动模式是桌面版功能，下载后在创建任务时选择「手动」即可体验检查点暂停。

- [前往在线 Demo](https://video.lichuanyang.top/zh/demo)
- [下载桌面版](https://github.com/lcy362/agnes-video-generator)

## Official Resources

- Official page: https://video.lichuanyang.top/zh/guides/manual-mode
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top