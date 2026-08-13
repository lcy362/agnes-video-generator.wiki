> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Learn-Tools.fa)

# AI 视频生成工具全景指南：从开源模型到在线平台

被 18 款工具搞晕？本文用一张矩阵一次讲清，并告诉你零显卡如何起步。

**AI 视频生成工具**是指输入文字、图片或参考图即可自动产出视频片段的软件，按价格与运行方式可分为工业级在线平台、免费开源本地模型和免费 API 在线工具三大阵营。对于没有显卡、想零成本起步的新手和中小企业来说，免费 API 驱动的在线工具（例如 Agnes Video Generator）是目前最省心的入口。

你大概也遇到过这种情况：搜「AI 视频生成工具」，跳出可灵、即梦、Sora、Runway、Wan2.1、HunyuanVideo、CogVideoX、LTX-Video……名字一大堆，到底哪个适合自己？本文面向刚入门的新手与预算有限的中小企业主，用一张 6 维矩阵把全市场切成三类，再给你选型决策树与三步实操。

> 📝 **作者注：** 本文由 Agnes Video Generator 项目作者基于一手实践撰写。文中涉及的开源模型（Wan2.1、HunyuanVideo、CogVideoX、LTX-Video、SkyReels-V2 等）均有公开的 arXiv 论文与技术报告，其能力边界以官方论文与实测为准，详见各页底部「参考资料与权威来源」。

> 📖 **Official page:** [AI 视频生成工具全景指南：从开源模型到在线平台](https://video.lichuanyang.top/zh/learn/tools)
> 🔗 **原文链接：** https://video.lichuanyang.top/zh/learn/tools

## 要点速览

- AI 视频生成工具按价格与运行方式分三大阵营：工业级在线平台（付费）、免费开源本地模型（需显卡）、免费 API 在线工具（零硬件）。
- 开源本地模型质量高但门槛在 GPU 硬件与部署；工业级平台能力强但按订阅或积分收费。
- Agnes Video Generator 走免费 API 模式，无需显卡、浏览器即出片，是零门槛起步的最佳拍档。
- 没有显卡也能做 AI 视频——使用免费 API 驱动的在线工具即可。
- 选型先看四件事：预算、硬件、一致性要求、单次时长需求。

## 一、什么是 AI 视频生成工具？

AI 视频生成工具是指输入文字、图片或参考图即可自动产出视频片段的软件，核心能力包括**文生视频（text-to-video）**与**图生视频（image-to-video）**。它与剪映等传统剪辑软件的本质区别是：前者「从无到有生成画面」，后者「对已有素材做剪辑」。

**核心能力：**

- **文生视频：** 只给一段文字提示词，模型凭空生成画面。这是 Agnes 模型 agnes-video-v2.0 支持的主能力之一。
- **图生视频：** 上传一张图片，模型把它「动起来」或向前后延伸成视频。Agnes 模型支持**单张参考图**的图生视频。
- **参考图条件化：** 用参考图锁定主体外观、风格或场景。工业级平台做得最彻底——可灵支持 1–4 张多图参考、即梦为每角色单独垫图、Sora 2 用「角色档案」跨片段复用。

### 它 ≠ 剪映：生成式 vs 剪辑式

| 维度 | AI 视频生成工具 | 传统剪辑软件（剪映/PR） |
| --- | --- | --- |
| 本质 | 从无到有**生成**画面 | 对已有素材**剪辑组合** |
| 输入 | 文字 / 图片 / 参考图 | 已拍好的视频、图片、音频 |
| 擅长 | 创意镜头、不存在的画面 | 节奏、转场、字幕、调色 |
| 关系 | 产出「素材镜头」 | 把镜头拼成「成片」 |

生成工具负责「造素材」，剪辑软件负责「拼成片」。二者不是替代，而是上下游。

## 二、一张表看懂：6 维分类矩阵

从 6 个维度把市面上的 AI 视频生成工具切成可对比的格子，覆盖 40+ 工具，下表为精选代表。

| 工具 | 类型 | 能力档次 | 价格 | 运行 | 开源 | 可定制 |
| --- | --- | --- | --- | --- | --- | --- |
| HunyuanVideo 1.5 | 模型 | 🏭 工业级 | 💻 需GPU | 脚本/Comfy | ✅ | ★★★ |
| Wan2.1（万象） | 模型 | 🏭 工业级 | 💻 需GPU | 脚本/Comfy | ✅ | ★★★ |
| Open-Sora 2.0 | 模型 | 🏭 工业级 | 💻 需GPU(大) | 脚本 | ✅ | ★★★ |
| CogVideoX | 模型 | ⚙️ 中等 | 💻 需GPU(4090) | 脚本/Comfy | ✅ | ★★★ |
| LTX-Video | 模型 | ⚙️ 中等 | 💻 需GPU(16G) | 脚本/Comfy | ✅ | ★★★ |
| SkyReels-V2 | 模型 | ⚙️ 中等 | 💻 需GPU | 脚本 | ✅ | ★★★ |
| ViMax | 流水线 | 🏭 工业级 | 💰 API Key | CLI/TUI | ✅(MIT) | ★★★ |
| MoneyPrinterTurbo | 流水线 | ⚙️ 中等 | 💰 LLM API | Web GUI | ✅ | ★★ |
| OpenCut | App | ⚙️ 中等 | 🈚 免费 | ☁️ 浏览器 | ✅ | ★★ |
| Agnes Video Generator（本站） | App/API | 🏭 工业级 | 🈚 免费API | ☁️ 在线 | ✅(MIT) | ★★ |

## 三大阵营全景

### ① 工业级在线平台：可灵 / 即梦 / Sora / Runway / Veo

这类是「开箱即用、能力最强」的付费阵营，代表产品可灵（Kling）、即梦（Seedance）、Sora 2、Runway Gen-4、Veo。它们把一致性、时长、音画同步做成了平台内的一等公民：

- 即梦 Seedance： 为每个角色单独添加参考图；Seedance 2.0 单次 4–15 秒，2.5 预告单段 30 秒。
- 可灵 Kling： 1–4 张多图参考、分层权重；主体库 3.0 跨镜头保持角色外观；续写可至 3 分钟。
- Sora 2： 角色档案（外观/服装/道具）跨片段复用；单次 20 秒，支持 extend；原生音画同步。
- Runway Gen-4： World Consistency 跨场景保持角色/地点一致；单次 5/10 秒。

**价格：订阅或积分制。适合有商业预算、要长叙事或多固定角色的专业团队。**

### ② 免费开源本地模型

这条路线免费、可控、数据不出本机，但门槛在硬件。代表模型Wan2.1（阿里）、HunyuanVideo 1.5（腾讯）、LTX-Video（16G 显存近实时）、SkyReels-V2（单段可达 60 秒）、CogVideoX（清华，RTX 4090 可跑、支持 LoRA）。这些开源模型均有公开论文可供查证其架构与能力边界。

代价是显存与电费：一张 RTX 4090 约 ¥13,000，云显卡租赁约 $0.34/小时起。开源本地模型「软件免费、硬件不免费」。适合有显卡或愿租云的极客、研究者。

### ③ 免费 API 驱动的在线工具：Agnes Video Generator

**Agnes Video Generator** 是一个免费的 AI 视频生成网站，前端调用Agnes 模型（agnes-video-v2.0 / agnes-image-2.1-flash）API。不用本地装模型、不用买显卡，填 Key 或直接在站内就能生成。

Agnes Video Generator

- 单次时长最长 20 秒（可选 5/10/15/18/20 秒，无续写能力）；
- 图生视频仅接收 1 张参考图；
- 不托管跨镜头人物/场景一致性（每次生成独立，需用同一参考图反复生成加外部剪辑对齐）；
- 不生成音轨（旁白由后端后加）。

一句话定位：Agnes 模型是「单段、单参考图、最长约 20 秒」的免费即出片引擎，强在零门槛与免费，弱在一致性托管与长叙事。

| 阵营 | 代表 | 价格 | 显卡？ | 适合谁 |
| --- | --- | --- | --- | --- |
| ① 工业级 | 可灵/即梦/Sora | 订阅/积分 | ❌ | 专业/商业团队 |
| ② 开源本地 | Wan2.1/CogVideoX | 免费(需GPU) | ✅ | 极客/有卡用户 |
| ③ 免费API在线 | Agnes Video Generator | 🈚 免费 | ❌ | 零门槛新手/中小企业 |

## 四、选型决策树

四个问题，照着答就能定位：

- Q1 预算多少？
- Q2 有显卡吗？
- Q3 需要跨镜头人物/场景一致性吗？
- Q4 单次要多长？

## 五、新手零门槛起步

不需要装环境、不需要显卡，三步出片。

1. **打开 Demo，选文生或图生。** 进入[免费 Demo](https://video.lichuanyang.top/zh/demo)页面，选「文生视频」直接写提示词，或「图生视频」上传一张参考图。
2. **写清楚提示词，定好参数。** 描述主体、动作、场景、镜头。想写出更稳的镜头，参考[AI 视频 Prompt 技巧](https://video.lichuanyang.top/zh/guides/prompt-tips)。
3. **生成、预览、下载，进剪辑拼长。** 生成完成后下载，把镜头导入剪映/PR，与旁白、字幕、音乐拼在一起即可。

## 六、常见问题 FAQ

**什么是 AI 视频生成工具？**

输入文字、图片或参考图即可自动产出视频片段的软件。与剪映的本质区别：前者从无到有生成画面，后者对已有素材做剪辑。

**AI 视频生成工具有哪几类？**

三大阵营：①工业级在线平台（付费）；②免费开源本地模型（需显卡）；③免费 API 在线工具（零硬件）。

**开源 AI 视频模型和在线平台有什么区别？**

开源模型代码公开、可自部署和微调，但需 GPU；在线平台厂商托管、浏览器即用、按订阅付费，一致性与长片能力更强但闭源。

**免费 AI 视频生成器有哪些？**

两条免费路线：开源本地模型（需显卡，如 CogVideoX）；免费 API 在线（Agnes Video Generator，零显卡、浏览器即出片）。

**没有显卡能做 AI 视频吗？**

能。用免费 API 驱动的在线工具（Agnes Video Generator）即可，无需本地显卡。

**Agnes Video Generator 是什么？**

免费的 AI 视频生成网站，调用 Agnes 模型 API。无需显卡、浏览器即出片。能力边界：单次最长约 20 秒、单参考图、不托管一致性。

**新手该选哪个？**

零预算无显卡 → Agnes Video Generator 三步起步；有卡爱折腾 → CogVideoX等开源模型；有商业预算 → 可灵/Sora等工业级平台。

## 七、总结与下一步

AI 视频生成工具分三大阵营——工业级在线（强在一致性与长片）、免费开源本地（强在免费可控但需显卡）、免费 API 在线（强在零门槛）；没有显卡也能做，用免费 API 工具即可；Agnes Video Generator 是零成本起步出素材镜头的最佳拍档，但要诚实看待其最长约 20 秒、单参考图、无一致性托管的边界。

- 想知道这些工具能产出哪些类型的内容？读系列第②篇 [AI 视频能做什么？七大产出类型与完整流水线 →](https://video.lichuanyang.top/zh/learn/outputs-pipelines)
- 想算清要花多少钱？读系列第③篇 [AI 视频制作成本大揭秘 →](https://video.lichuanyang.top/zh/learn/cost-control)
- 想直接动手？ [免费生成你的第一段视频 →](https://video.lichuanyang.top/zh/demo)

AI 视频的门槛，比大多数人以为的低——你缺的从来不是显卡，而是一个能立刻开始的入口。

## Official Resources

- Official page: https://video.lichuanyang.top/zh/learn/tools
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top