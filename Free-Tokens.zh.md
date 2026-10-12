> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fa)

# 免费 Token：免费获取文本模型 API 的两个渠道

把 AMD Radeon Cloud 与 OpenRouter 的免费模型接入 Agnes Video Generator 的文本供应商，零成本也能跑 AI 编剧与提示词

从 v7.0.0 起，Agnes Video Generator 的文本生成层支持接入第三方供应商。也就是说，AI 编剧、场景提示词、诗歌拆分、稿件分段、图像提示词改写这些原本由内置 Agnes 模型完成的工作，可以交给你自己配置的免费模型来做。下面两个渠道目前值得一用：AMD 官方的 Radeon Cloud 免费模型 API，以及 OpenRouter 上以 `:free` 结尾的免费模型。

> 📖 **Official page:** [免费 Token：免费获取文本模型 API 的两个渠道](https://video.lichuanyang.top/zh/guides/free-tokens)
> 🔗 **原文链接：** https://video.lichuanyang.top/zh/guides/free-tokens

## 两个免费渠道

### AMD Radeon Cloud — AMD 官方免费模型 API

文本模型当前推荐 AMD Radeon Cloud —— AMD 官方免费模型 API。现已支持接入其他厂商的免费模型（付费模型当然也可以使用，但没有必要）。

- 领取入口：登录 Token Factory 的 Public Free Model APIs 即可获取 Key（手机号 / 邮箱 / GitHub 登录均可，无需绑定银行卡）。
- 协议选择「OpenAI 兼容」，Base URL 见下方。
- 免费共享端点提供多个主流模型（如 DeepSeek-V4-Flash、Qwen3.8-Flash-Next、MiniCPM5-1B），一个 Key 通用全部模型，具体以页面实际展示为准。
- 注意：共享端点按 Key 与 IP 限流并有每日上限，适合调试与轻量文本任务，不建议当作生产级高并发接口。

**Base URL（OpenAI 兼容协议）**: `https://developer.amd.com.cn/radeon/api/v1`

- [前往 Token Factory 领取 Key](https://developer.amd.com.cn/radeon/modelapis)

### OpenRouter — 免费模型聚合网关

OpenRouter 把多家厂商的模型聚合成一个 OpenAI 兼容端点，其中大量模型提供免费变体：模型 ID 以 `:free` 结尾就能免费调用，一个 Key 通用全部模型。想一次拿到多种模型、或想对比不同模型文风时很省事。

- 领取入口：注册 OpenRouter 账号（Google / GitHub 登录即可），在 Keys 页面创建 API Key，无需绑定银行卡。
- 免费模型示例：`z-ai/glm-5.2:free`、`qwen/qwen3.8-27b:free`、`google/gemma-4-31b-it:free`、`nvidia/nemotron-3-super-120b-a12b:free` 等；清单随时增减，以官方免费模型列表为准。
- 限流：免费变体有每分钟与每日请求上限，档位按账号历史累计购买额度划分，多开账号或 Key 无法绕过；上游厂商限流时也会返回 429，重试即可。
- 用法：协议同样是「OpenAI 兼容」，Base URL 见下方，把模型 id（带 `:free` 后缀）填进供应商的模型列表即可。

**Base URL（OpenAI 兼容协议）**: `https://openrouter.ai/api/v1`

- [前往 OpenRouter 创建 Key](https://openrouter.ai/keys)

## 在自托管版本里接入的步骤

1. 1. 在 AMD 或 OpenRouter 拿到免费 Key。
2. 2. 部署自托管版本 v7.0.0 或更新版本（网页版 Studio 目前仍使用内置 Agnes 文本模型，暂未开放第三方配置）。
3. 3. 打开本地 Web UI（默认 http://localhost:8765），进入设置里的「供应商管理」，点击新增供应商。
4. 4. 协议选「OpenAI 兼容」，填入上面对应的 Base URL 与你的 Key；在模型列表点「拉取」或手动填模型 id，保存后把文本模型切到该供应商的模型。

## 注意事项

- 该能力目前只在自托管版本（v7.0.0 及以上）提供：网页版 Studio 仍使用内置 Agnes 文本模型，后续版本会跟进。
- 免费额度有限且随时可能调整：先用小任务试通，再决定是否当作日常主力。
- Key 只保存在你自己的自托管实例（或浏览器）里，不会上传到本站；但请不要公开分享 Key。
- 图像与视频模型暂未找到合适的免费替代，因此暂不支持配置；如有好用的模型，欢迎在 GitHub 提 Issue 或 Discussion。

## 开始创作

配置好免费文本模型后，AI 编剧、场景提示词与图像提示词都会走你自己的供应商，视频生成依旧免费。

- [打开网页版 Studio](https://video.lichuanyang.top/zh/studio)
- [自托管配置说明](https://video.lichuanyang.top/zh/guides/self-hosting)

## Official Resources

- Official page: https://video.lichuanyang.top/zh/guides/free-tokens
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top