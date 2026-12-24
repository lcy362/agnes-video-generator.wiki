> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Infistar-Paid-Models.fa)

# Infistar 付费档：使用流程与模型推荐

可选的第三方付费通道：自备一个 Infistar API Key，就能在同一套流程里用上更强的文本、图像与视频模型。免费档完全不受影响。

Agnes Video Generator 本身完全免费、开源。Infistar（无限星河AI）是与我们合作的第三方多模型 API 网关，作为可选付费档接入：一个 Key 调用多家模型，按量以人民币计费，费用由 Infistar 直接收取，本工具不代收、不加价。不填 Infistar 的 Key，所有免费功能照常使用。

> 📖 **Official page:** [Infistar 付费档：使用流程与模型推荐](https://video.lichuanyang.top/zh/guides/infistar-paid-models)
> 🔗 **原文链接：** https://video.lichuanyang.top/zh/guides/infistar-paid-models

## 两档怎么分工

- **免费档 · Agnes（默认）** — 开箱即用，无需付费、无需信用卡；日常出片先用它。
- **付费档 · Infistar（可选）** — 第三方付费服务，需自备 Infistar API Key，按量计费。想要更强的模型时，文本 / 图像 / 视频可分别切过去，用法与免费档完全一致。

切换只改变模型来源，不改变任务流程、按钮与参数；随时一键切回免费档。

## 使用流程（约 3 分钟）

1. **注册 Infistar 账号** — 通过本页底部的专属链接注册，新用户直接送 ¥5 体验金，够先跑十来条短视频测试。
2. **创建并复制 API Key** — 在 Infistar 控制台创建一个 API Key（令牌）并复制。Key 只保存在你自己的电脑或浏览器里，不会上传到我们的任何服务器。
3. **在工具里填入 Key** — 网页版：工作台「设置 → 高级：接入 Infistar（付费模型）」；下载版：「设置 → 供应商管理 → Infistar」。网关地址默认全球站 infistar.ai/v1，国内网络可切到 infistar.cc/v1。
4. **测试连接并保存** — 点「测试连接」——这是一次只读的模型列表查询，不产生任何费用。通过后保存，付费档即可启用。
5. **按类型选模型** — 文本、图像、视频三类可以分别选择免费或付费。下拉里是精选推荐（见下表），也可以直接填 Infistar 目录里的任意模型 ID。
6. **开始生成** — 流程与免费档一模一样；任务卡会标注当前档位与模型。不想用了，一键切回免费档。

## 模型推荐（合作方精选）

下面 8 个模型是 Infistar 针对「脚本拆解 → 分镜首帧 → 成片」这条链路给出的推荐组合，已放进工具的预置下拉。价格为 Infistar 提供的参考价（2026-12-24），具体以 infistar.cc 模型页展示与实际账单为准。

### 文本 · 脚本拆解 / 分镜 / 字幕

| 模型 | 参考价 | 适合做什么 |
| --- | --- | --- |
| `deepseek-v4.1-flash` | 输入 ¥0.14 / 百万 tokens · 输出 ¥0.57 / 百万 tokens | 跑批量脚本和日常分镜成本极低，适合做默认文本模型。 |
| `gemini-3.6-flash` | 输入 ¥0.54 / 百万 tokens · 输出 ¥2.68 / 百万 tokens | 多模态理解和结构化输出很稳，适合复杂分镜与格式化输出。 |

### 图像 · 分镜首帧 / 角色 / 配图

| 模型 | 参考价 | 适合做什么 |
| --- | --- | --- |
| `gpt-image-2.5-flare` | 按张计费，1K 低至 ¥0.02 起 / 张 | 批量出分镜首帧与配图的首选。 |
| `gpt-image-2.5-sunburst` | 按张计费，1K 低至 ¥0.02 起 / 张 | 与 flare 同系的另一档位，可对比出图效果后固定使用。 |
| `gemini-3.1-flash-lite-image` | 输入 ¥0.81 / 百万 tokens · 输出 ¥4.84 / 百万 tokens | 适合高并发 1K 生图与图像编辑。 |

### 视频 · 文生视频 / 图生视频

| 模型 | 参考价 | 适合做什么 |
| --- | --- | --- |
| `doubao-seedance-2.0-mini` | 480p 约 ¥0.13 / 秒（5 秒约 ¥0.64）· 720p 约 ¥0.29 / 秒 | 高频轻量生成的性价比之选，支持多参考素材。 |
| `wan3.0-video` | 约 ¥0.26 / 秒（5 秒约 ¥1.32） | 支持文生视频、图生视频与多模态参考。 |
| `happywan` | 480p 约 ¥0.23 / 秒（5 秒约 ¥1.15）· 720p 约 ¥0.46 / 秒 | 支持首尾帧与视频延长。 |

以上为参考价，实际价格以 infistar.cc 模型页展示为准；任务失败 / 取消按 Infistar 规则全额退回。

## ¥5 体验金能跑多少

按 480p、5 秒一条粗算（约 ¥0.6–1.3 / 条），注册送的 ¥5 体验金够跑十来条短视频测试，先把「脚本 → 分镜 → 成片」整条流程跑通；之后按量充值几块钱就能接着用。建议先用低分辨率短时长验证效果，满意后再上 720p 或更长时长，成本更可控。

## 注意事项

- Infistar 是第三方付费服务：费用由 Infistar 按其标价收取，本工具不代收、不加价；免费档与工具本身完全不受影响。
- 两档的 Key 相互隔离：Infistar 的 Key 只发给 Infistar 网关，Agnes 的 Key 只发给 Agnes，互不混用。
- 某个模型报错或下架时，换一个推荐模型或填其他模型 ID 即可，不影响任务流程。
- 余额不足或 Key 失效时任务会明确报错，不会自动切到免费档；切回免费档永远只需要一次点击。

## 下一步

- [通过专属链接注册 Infistar（送 ¥5 体验金）](https://www.infistar.cc/register?aff=QKXYFA2A&ref_source=link)
- [打开网页版工作台直接试](https://video.lichuanyang.top/zh/demo)
- [先看免费档入门指南](https://video.lichuanyang.top/zh/guides/getting-started)

付费档是可选增强，不是门槛：先用免费档把流程跑熟，想要更强模型时再按量付费，几块钱就能继续。

## Official Resources

- Official page: https://video.lichuanyang.top/zh/guides/infistar-paid-models
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top