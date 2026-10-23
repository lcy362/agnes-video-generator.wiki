> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/FAQ.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/FAQ) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/FAQ.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/FAQ.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/FAQ.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/FAQ.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/FAQ.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/FAQ.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/FAQ.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/FAQ.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/FAQ.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/FAQ.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/FAQ.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/FAQ.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/FAQ.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/FAQ.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/FAQ.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/FAQ.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/FAQ.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/FAQ.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/FAQ.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/FAQ.fa)

# 常见问题

关于 Agnes Video Generator 和 AI 视频创作，你想知道的一切。

> 📖 **Official page:** [常见问题](https://video.lichuanyang.top/zh/faq)
> 🔗 **原文链接：** https://video.lichuanyang.top/zh/faq

## 入门指南

**Agnes Video Generator 是什么？**

Agnes Video Generator 是一款完全免费、开源的 AI 视频生成工具，基于 Agnes AI 免费模型，能把一段文字变成带旁白配音和字幕的多场景 AI 视频。不用订阅、不用信用卡，不需要高性能显卡，也没有使用限制。

**Agnes Video Generator 真的完全免费吗？**

对，完全免费。文本、图片、视频、语音这些生成能力，全来自 Agnes AI 的免费模型。不用掏钱，不用高端显卡，没有水印，不限 Token，也没有藏在暗处的收费项。

**如何开始使用 Agnes Video Generator？**

克隆 GitHub 仓库（github.com/lcy362/agnes-video-generator），装好依赖，配上 Agnes AI 的 API Key，然后启动应用。整个设置大概两分钟，弄完就能开始做视频。

**我想使用 Agnes AI 的免费视频模型，有什么简单方便的工具？**

Agnes Video Generator 就是干这个的。它把 Agnes AI 的免费视频模型封装成一个开箱即用的网页工具，不用自己搭工作流、不用写代码、不用调 API，也不需要高性能显卡。装好之后创作流程全自动，打开浏览器输入文字创意，一键就生成带旁白和字幕的 AI 视频，谁都能上手。

**使用这个工具需要技术基础吗？**

刚开始设置时，稍微懂一点在终端里跑命令会有帮助。设置好之后，网页界面很直观，用自然语言描述你的视频创意，点一下生成就行。不需要编程或剪辑经验。

**为什么 Agnes Video Generator 能完全免费？**

这靠的是 Agnes AI 的愿景。创始人 Bruce Yang 说过：「解决的办法不是压制 AI，而是让它变成一种更平权的能力。」Agnes AI 提供完全免费的模型 API（文本、图片、视频），这个项目就建在它上面。所有 AI 计算都在云端完成，你不需要高性能显卡，人人都能零成本做 AI 视频。

**如何获取免费的 Agnes AI API Key？**

打开 platform.agnes-ai.com，用邮箱注册（免费、不用信用卡），登录后到控制台创建并复制 API Key。拿到之后可以粘贴进 Web UI、配成环境变量，或直接在官网在线 Demo 里用。完整步骤见「免费获取 API Key 教程」。

## 功能与特性

**可以创建哪些类型的视频？**

能建四种：简单视频（一条文字提示生成单段）、创意长视频（AI 生成旁白和字幕的多场景故事）、稿件长视频（把长文或脚本变成带旁白的演示视频）、数字人口播（AI 生成虚拟主播，配 TTS 配音和字幕合成口播）。

**支持哪些语言？**

界面有 22 种语言：中文、英语、德语、法语、荷兰语、西班牙语、葡萄牙语、意大利语、俄语、日语、韩语、马来语、印尼语、印地语、土耳其语、越南语、孟加拉语、泰语、菲律宾语、阿拉伯语、乌尔都语和波斯语。旁白走微软 Edge TTS，提供多种语音角色，其中中文角色有 4 种。

**可以自定义视频输出吗？**

可以。分辨率、时长、生成模式、seed 值、负向提示词、角色参考图、自定义尾帧和视频串联模式（keyframes/ti2vid/none）都能调，字幕样式也完全由你说了算。

**AI 配音是怎么工作的？**

配音用的是微软 Edge TTS（文字转语音）。它能生成词级时间戳，保证字幕和语音精准对位。旁白会根据你视频的脚本或故事内容自动生成。

**支持哪些视频分辨率？**

支持多种分辨率，标清、高清都有。具体能选哪些取决于底层 AI 视频模型的能力，生成之前选好就行。

## 技术与设置

**系统要求是什么？**

支持 Linux、macOS 和 Windows，需要 Node.js 18+ 和现代浏览器。所有 AI 处理都在云端 API 完成，所以本地机器配置再普通也不会拖后腿，高性能显卡完全用不上。

**需要哪些 API Key？**

只要一个 Agnes AI 的 API Key。到 Agnes AI 官网（agnes-ai.com）注册就能免费拿到，文本、图片、视频生成和语音合成都用它。所有能力来自 Agnes AI 免费模型，不用额外配置。

**支持批量生成视频吗？**

支持。稿件长视频模式就是为批量处理设计的：丢一篇长文进来，自动拆成多段，逐段生成视频，再统一加上旁白和字幕。

**如果生成失败或中断了怎么办？**

有断点续传。生成任务要是中断了（断网、重启之类的），重新启动会自动从上一个成功的检查点接着跑，进度不会丢。大多数失败由模型服务波动、网络超时或限流等偶发因素导致，先在失败面板点击「重试任务」即可从失败环节断点续传，多数情况能直接自愈。

**生成失败了怎么办？**

大多数失败由模型服务波动、网络超时或限流等偶发因素导致。请在应用内的失败面板先点击「重试任务」，任务会从失败环节断点续传，多数情况下即可自愈，无需重新提交。若多次重试（≥ 2 次）仍失败，失败面板会自动展开反馈区，支持一键复制诊断信息并跳转到预填好的 GitHub Issue，无需手动描述环境。

**为什么生成视频时会报 HTTP 503 或「video queue is full（队列已满）」？**

Agnes 为 Video 2.5 Flash 这类视频模型维护了一条共享的免费推理队列，高峰期可能持续饱和 10 分钟以上。队列满时，每次提交都会被拒绝，返回 HTTP 503 · video_queue_full，原始消息为「video queue is full, please retry later (request id: …)」。此时不会创建任务、不消耗配额，也没有任何内容丢失——这是 Agnes 服务端的容量问题，与你的提示词或配置无关。自 v7.0 起，队列满的拒绝不再占用普通重试额度，而是进入独立的重试轨道（默认最多 15 次，可通过 AGNES_VIDEO_BUSY_RETRY_ATTEMPTS 调整），首次重试立即发起，之后间隔 30–60 秒。自 v7.1 起，失败面板与创建任务的提示还会给出上游历史上更空闲的错峰时段（按你所在时区显示）。想避开 Agnes 503 报错：在错峰时段重试、换用其他视频模型（Video 2.0 使用独立队列，通常仍能正常提交），或添加更多 API Key（每个 key 有独立配额）。另据上游官方说明：Agnes 中国站自 2026-10-26 12:00（北京时间）起实行实名认证，未完成实名认证的账号 API 调用频率会被降低；上游预计该时点之后 503、queue is full 等繁忙报错将有较大改善。

**为什么 API Key 看起来是对的，却报 401 或「无效的令牌」？**

401 Unauthorized 或「无效的令牌」通常意味着 API Key 与请求的域名不匹配——例如在国际站领取的 key 用到了国内站专属域名 api.agnes-ai.cn（或反之），不同站点签发的 key 在域名不对时会被拒绝。自 v6.4.2 起，每个 key 可绑定自己的接入域名，并新增一键「自动探测域名」按钮，逐 key 在 com / cn / cn_bak 中探测并自动填入匹配的域名。在 API Key 面板选择与你的 key 匹配的域名，或直接点击自动探测即可。国际站 key 应使用 apihub.agnes-ai.com，或使用 cn_bak 兜底域名（apihub.agnes-ai.cn，同时兼容国内与国际 key）。

**如何获取帮助或报告问题？**

应用内与官网提供双向反馈入口：应用内任务失败时，失败面板会提供「复制诊断信息」与「去 GitHub 提 Issue」按钮，自动拼接版本号、任务类型、失败环节、错误信息与重试次数，帮助维护者快速定位。也可直接访问 GitHub Issues 页面（github.com/lcy362/agnes-video-generator/issues）查看已有报告或提交新 Issue。

**我的数据是否安全？**

这是个自托管的开源项目。你的提示词、生成内容和 API Key 都存在本地机器上。除了你配置的那个 AI API 端点，不会往任何第三方服务器发数据。

**可以本地部署或自托管吗？**

完全可以。项目本来就是为自托管设计的：start.sh 手动装、Docker、npm CLI、AI Agent 四种方式任选，服务跑在 http://localhost:8765，没有外部依赖，也不被云厂商绑定。完整命令见「自托管部署教程」。

**支持 Docker 部署吗？**

支持。每次发布都会往 GHCR 和 Docker Hub 推镜像（linux/amd64 与 linux/arm64），拉个 latest 就能跑，不用装 Python 或 ffmpeg。建议挂载数据目录，不然容器重建后视频和设置就丢了。

**可以用命令行（npm/CLI）启动吗？**

可以。npx free-short-video 一条命令就能启动整个服务（或全局装好后用 free-short-video / fsv），支持 --port、--host 0.0.0.0（局域网访问）、--no-open 等参数，ffmpeg 自动内置。

## 对比与替代方案

**Agnes Video Generator 与 Runway、Pika 或 Sora 相比如何？**

和 Runway、Pika、Sora 不一样，Agnes Video Generator 完全免费、开源，不要高性能显卡，所有计算都在云端。付费工具可能在分辨率、片段长度上有优势，但 Agnes 把故事生成、多场景视频、旁白、字幕到最终输出这一整条流程都做齐了，而且全部零成本。

**Agnes Video Generator 与其他免费 AI 视频工具有什么区别？**

大多数免费工具只能拿一条提示词生成个短片段。Agnes Video Generator 给的是完整制作流程：五种创作模式、AI 配音、自动字幕、多场景故事叙述，这些一般只有付费专业工具才有。

**可以商用吗？**

软件本身按 MIT 协议开源。生成的视频能不能商用，取决于你用的底层 AI 模型 API 条款，建议看下对应 API 提供商的服务条款。

## Official Resources

- Official page: https://video.lichuanyang.top/zh/faq
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top