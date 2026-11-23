> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fa)

# 六种任务类型的提示词写法

文生视频、创意长视频、稿件长视频、诗词视频、数字人口播——一页说清六种任务类型的 Prompt 写法

写提示词之前，先想清楚你要用哪种模式：文生视频（单段描述，也可附参考图锁定主体）、多镜头故事（故事线 + 场景清单）、稿件长视频（整篇稿件自动拆段）、诗词视频（逐句拆分原诗生成画面）还是数字人口播（参考形象图 + 口播稿件，配音和字幕自动生成，详见「旁白与字幕」）。六种模式写法各有侧重，下面逐一拆开讲。所有模式都受同一套限制：约 16 次请求/分钟、最高 720P、单段 4–12 秒。

> 📖 **Official page:** [六种任务类型的提示词写法](https://video.lichuanyang.top/zh/guides/prompt-tips)
> 🔗 **原文链接：** https://video.lichuanyang.top/zh/guides/prompt-tips

## 六种任务类型，六套写法

由模式决定写法重点，再套用通用要点。

| Mode | What to write | Try an example |
| --- | --- | --- |
| 文生视频（单段描述） | 用一段话直接描述画面：场景、主体、动作、光线一次写完。像写字幕旁白一样具体，每个词都要能画出来。若需锁定主体一致性，可在描述之外附一张参考图（图生视频）。 | 示例：简易文生视频 |
| 创意长视频（多镜头） | 先写故事线（一句话剧情），再逐场写场景清单：时间、地点、人物、动作、氛围。模型会按清单逐段生成再拼接，适合故事片、解说长视频。 | 示例：创意长视频 |
| 稿件长视频 | 直接把整篇长文/稿件交给模型：AI 按阅读时长自动拆段，每段生成对应画面，统一配音与字幕后拼接成片。适合解说、课程内容。 | 示例：稿件长视频 |
| 诗词视频 | 输入一首诗，AI 逐句拆分场景：原句作为旁白朗读与字幕，画面按诗意逐句生成，最后拼接成意境短片。适合古诗、诗歌意境动画。 | 示例：诗词视频 |
| 数字人口播 | 参考形象图 + 一篇口播稿件。形象由参考图决定、语气由稿件决定；配音和字幕自动生成，适合口播、知识讲解、产品介绍。 | 示例：数字人口播 |

## 通用写法要点

**具体化描述**

把一个笼统概念书写成画面。「一个女孩」不如「穿红裙的女孩在雨后的站台踮脚转圈」。能画出来的词，模型才看得见。

**分句镜头语言**

用句号和分号规划镜头与节奏：一句一个镜头、一个动作。别把三件事塞进一句话里。

**像摄影师那样描述**

写明光源、明暗、景深、机位：例如「暖黄侧光」「浅景深特写」「低机位仰拍」。光与机位对了，质感立刻上台阶。

**开头一句定风格**

在开头用一句话锁定整体风格，例如「赛博朋克霓虹」「水墨插画风」。风格定了，后续每个镜头都不会跑偏。

## 常见雷区

- **一段塞十个镜头** — 「爆炸＋追逐＋爱情」全挤进一句话，模型只能随机取一处，画面乱套。一次写一个镜头，多镜头交给创意模式。
- **只写形容词不写画面** — 「美、震撼、酷炫」不是指令，是评价。把它们翻译成光、镜、动作和构图，模型才拍得出来。
- **忽视主体一致性** — 连续镜头或多个场景中角色长相飘忽，往往是 Prompt 没给参考图、也没统一描述。给图或用参考图模式，是保证一致的手段。

## 打开 Demo 试一句

按上面的思路写一句 Prompt，粘贴进在线 Demo 立即生成。

- [立即体验 →](https://video.lichuanyang.top/zh/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/zh/guides/prompt-tips
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top