> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Studio.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Studio) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Studio.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Studio.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Studio.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Studio.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Studio.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Studio.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Studio.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Studio.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Studio.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Studio.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Studio.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Studio.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Studio.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Studio.fa)

# 什么是 AI 免费在线生成短视频

AI 免费在线生成短视频，说的就是这种玩法：不用下载软件、不用会剪辑，直接在浏览器里输入一段文字创意（故事、产品介绍、口播脚本都行），AI 自动完成场景拆分、逐段生成视频，最后在本地拼接成完整短视频。FreeShortVideo Studio（免费短视频工坊）就是这类产品里的代表：完全免费、纯网页运行，AI 编剧把创意自动拆成 2-5 个场景，每个场景用限时免费的 Video 2.5 Flash（agnes-video-2.5-flash）生成 5–12 秒片段，最后在浏览器本地用 ffmpeg.wasm 统一分辨率拼接导出，全程不用 GPU、不用绑信用卡。

> 📖 **Official page:** [什么是 AI 免费在线生成短视频](https://video.lichuanyang.top/zh/studio)
> 🔗 **原文链接：** https://video.lichuanyang.top/zh/studio

## 三步免费在线生成短视频

1. **输入创意**

用一句话描述视频主题，例如「一只小猫从城市流浪到找到温暖家园的治愈故事」。创意越具体，拆分出的场景越连贯。
2. **AI 拆分并生成**

AI 自动把创意拆分为 2-5 个场景，并用 Video 2.5 Flash（agnes-video-2.5-flash）逐段生成，每段 5、8、10 或 12 秒，大约几分钟一段。画面比例为 16:9、9:16 或 1:1。
3. **拼接下载**

所有场景生成完成后，视频在浏览器本地统一分辨率并拼接为最终短视频，一键下载到本地。

## 为什么用它免费在线生成短视频

- **完全免费** — 使用免费 Agnes API Key 即可，无订阅、无信用卡、无隐藏费用。
- **多场景成片** — AI 编剧自动拆分 2-5 个场景并衔接情节，生成叙事更完整的短视频。
- **无需安装与显卡** — 纯网页运行，视频生成在云端完成，本地不需要安装任何软件或高性能显卡。
- **断点续传** — 任务列表与进度保存在本地浏览器，中途中断可随时续传，不浪费等待时间。
- **自动重试** — 提交失败自动线性退避重试，轮询失败自动恢复，尽可能保证每个场景生成成功。
- **竖屏社交友好** — 支持 9:16 竖屏比例，适合抖音、快手、视频号、TikTok 等竖屏短视频平台。

## 网页版与本地版（free-short-video 包）怎么选

| 对比项 | FreeShortVideo Studio 网页版 | free-short-video npm / Docker 本地版 |
| --- | --- | --- |
| 安装方式 | 无需安装，浏览器打开即用 | npm 一键启动或 Docker 部署 |
| 运行位置 | 云端生成 + 浏览器本地拼接 | 本机自托管，数据不出本地 |
| AI 配音与字幕 | 一期暂未开放，规划中 | 内置 Edge-TTS 配音与字幕 |
| 适用人群 | 想免部署快速上手的创作者 | 开发者与有部署能力的用户 |
| 费用 | 免费（自带免费 Agnes Key） | 免费开源（MIT） |

## 同一产品家族：free-short-video 本地版

FreeShortVideo Studio 是 free-short-video 产品家族的网页版。本地版以 npm 包 / Docker 镜像发布，内置 AI 配音与字幕，适合喜欢自托管部署的开发者和创作者。两个版本共享同一套免费 Agnes AI 模型，能力互补、完全免费。

## 关于「AI 免费在线生成短视频」的常见问题

**FreeShortVideo Studio 免费吗？**

完全免费。只需在前端填入免费 Agnes API Key（仅保存在本地浏览器），无需付费、无需信用卡。

**在线生成短视频需要下载软件吗？**

不需要。这是纯网页版工具，电脑或手机浏览器打开即可使用；视频生成在云端完成，拼接在浏览器本地完成。

**一次能生成多长的短视频？**

AI 把创意拆成 2–5 个场景，每段可选 5、8、10 或 12 秒。2 段 5 秒大约 10 秒，5 段 12 秒大约 1 分钟。

**生成一个短视频需要多久？**

场景拆分约 10-20 秒；每段视频生成约 3-5 分钟。多个场景按每分钟 1 次的频率串行提交，全部完成后自动拼接。

**支持竖屏（9:16）短视频吗？**

支持 16:9、9:16 和 1:1。9:16 适合竖屏平台。Video 2.5 Flash 的 9:16 成片有时会躺倒 90°，构图仍是竖屏，下载后旋转即可。

**中途关掉页面任务会丢吗？**

不会。任务列表与进度保存在浏览器本地（localStorage），重新打开页面即可从断点续传。

**生成的视频可以商用吗？**

能否商用取决于所用 Agnes API Key 对应的使用条款，商用前建议先确认 Key 的授权范围。

**网页版和 free-short-video 本地版有什么区别？**

网页版免部署、开箱即用；本地版（npm / Docker）内置 AI 配音与字幕，适合自托管。两者共用同一套免费 Agnes AI 模型。

## Official Resources

- Official page: https://video.lichuanyang.top/zh/studio
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top