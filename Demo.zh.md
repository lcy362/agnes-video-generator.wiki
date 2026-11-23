> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Demo.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Demo) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Demo.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Demo.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Demo.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Demo.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Demo.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Demo.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Demo.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Demo.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Demo.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Demo.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Demo.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Demo.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Demo.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Demo.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Demo.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Demo.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Demo.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Demo.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Demo.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Demo.fa)

# 免费在线 AI 视频生成器与图片生成器（图像 · 简单视频 · 创意视频）

输入提示词，即刻生成 AI 视频和图片

这个页面是 Agnes Video Generator 的在线工作台。图像生成、单镜短片、多镜成片是同一套工具的三个档位：单镜短片是默认入口；打开「网页版」会直接进入多镜成片。图像模型是 agnes-image-2.5-flash。视频模型是限时免费的 Video 2.5 Flash（agnes-video-2.5-flash）。开始前把免费 Agnes API Key 填进页面顶部，Key 只写在这台浏览器里。

> 📖 **Official page:** [免费在线 AI 视频生成器与图片生成器（图像 · 简单视频 · 创意视频）](https://video.lichuanyang.top/zh/demo)
> 🔗 **原文链接：** https://video.lichuanyang.top/zh/demo

## 在线体验

| 能力 | 详情 |
| --- | --- |
| 完全免费，无需信用卡 | 网站不收费。自备一个免费的 Agnes API Key 即可生成，不用订阅，也不用绑卡。 |
| 浏览器里完成，不用安装 | 图像、单段视频和多场景拼接都在网页里进行。多镜成片的成片在浏览器本地拼接后下载。 |
| 图像生成 | 调用 agnes-image-2.5-flash，支持方形、横屏、竖屏三档尺寸。 |
| 单镜短片 | Video 2.5 Flash：文生视频、最多 5 张参考图、首尾帧；时长 4–12 秒；比例有 21:9、16:9、4:3、1:1、3:4、9:16。 |
| 多镜成片 | 一句创意拆成 2–5 个场景，每段 5、8、10 或 12 秒，再在浏览器里接成一条。从「网页版」进入会直接打开这一档。 |

## 应用场景

- **风景与自然动态** — 用提示词生成流动的海浪、飘动的云、森林光影等自然动态画面。
- **产品宣传短片** — 为电商或落地页快速生成产品展示动画，无需拍摄与剪辑。
- **社媒竖屏视频** — 直接生成 9:16 竖屏短视频，适配抖音、Reels、Shorts 等平台。
- **AI 艺术插画** — 一句话生成概念插画、海报素材，以及国风或赛博朋克风格的艺术图。
- **概念图与配图** — 为文章、PPT、演示文稿快速生成专属配图与视觉概念。
- **头像与角色设定** — 生成人物头像、游戏角色或虚拟形象的概念草图。

## 常见问题

**这个在线生成器免费吗？**

网站本身不收费，也不需要信用卡。你需要一个免费的 Agnes API Key，它只保存在当前浏览器的 localStorage 里。

**需要下载或安装软件吗？**

不需要。三个档位都在网页里完成。多镜成片拼接使用浏览器里的 ffmpeg.wasm，不用单独安装 ffmpeg。

**单镜短片用哪个模型，要等多久？**

模型是 agnes-video-2.5-flash（Video 2.5 Flash），单段 4–12 秒。页面每 30 秒查询一次状态，最长等待 15 分钟。队列空闲时常见几分钟完成，免费队列忙时会更久。

**支持图生视频和首尾帧吗？**

支持。参考图最多 5 张，也可以填写参考音频地址。首尾帧必须上传首帧，尾帧可选；这一档的成片比例由上游固定为方形。

**多镜成片和单镜短片有什么不同？**

单镜短片生成一段成片。多镜成片先把一句创意拆成 2–5 个场景，逐段生成后再在浏览器里拼接。导航里的「网页版」会直接打开多镜成片。

**出现 503 或 video queue is full 怎么办？**

这表示免费队列已满，任务还没有创建，也不消耗额度。页面会自动重试。仍然满员时错峰再试。更完整的说明在「即梦与队列」问答页。

**9:16 竖屏为什么看起来是横的？**

Video 2.5 Flash 的 9:16 成片有时会躺倒 90°，构图本身仍是竖屏。下载后旋转即可。这是上游的已知问题。

## Official Resources

- Official page: https://video.lichuanyang.top/zh/demo
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top