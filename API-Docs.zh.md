> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fa)

# 视频生成 API：免费 AI 视频 / 图片生成接口

用两行请求把文字变成视频：提交任务 → 轮询状态 → 取回视频。免费、不用显卡、对开发者友好。

Agnes 开放 API（Base URL 是 https://apihub.agnes-ai.com），给免费视频和图片模型提供编程接口。典型用法是：先 POST 建一个任务，然后轮询状态直到完成，最后从返回的 video_url 下载成片。全程 Bearer 认证，限速每分钟 16 次，撞上 429 会自动指数退避重试。

> 📖 **Official page:** [视频生成 API：免费 AI 视频 / 图片生成接口](https://video.lichuanyang.top/zh/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/zh/api-docs

## API 端点

| Method | Endpoint | 描述 |
| --- | --- | --- |
| POST | /v1/videos | 创建视频生成任务。Body：model（agnes-video-2.5-flash）、prompt、width/height、num_frames、frame_rate。返回任务 ID。 |
| GET | /agnesapi | 按 video_id 轮询视频任务状态，返回 status（pending/completed/failed）、progress 与完成后的 video_url。 |
| POST | /v1/images/generations | 创建图片生成任务，model 用 agnes-image-2.5-flash，附带 prompt 与 size。 |
| GET | /v1/models | 列出当前可用的文本、图片、视频模型及其 model_id。 |

## API 特性

- 完全免费且无需显卡：模型都在云端运行，用你的 Key 即可调用
- 文本 / 图片 / 视频统一入口，一个 Key 通吃
- 异步任务 + 短轮询（约 30 秒一次，最长 15 分钟）
- 提示词支持中文等多语言，直接用自然语言描述画面
- 分辨率、帧数、时长可选，输出 720p（横屏 1152×768、竖屏 768×1152、方形 1024×1024）
- 限速 16 次 / 分钟，自带 429 指数退避

## 快速开始示例

```python
# 步骤 1 — 提交视频任务
import requests, time

API_KEY = "your_api_key"   # 在 platform.agnes-ai.com 免费获取
BASE = "https://apihub.agnes-ai.com"

headers = {"Authorization": f"Bearer {API_KEY}"}
resp = requests.post(f"{BASE}/v1/videos", headers=headers, json={
    "model": "agnes-video-2.5-flash",
    "prompt": "一只白狐漫步在薄雾中的竹林",
    "width": 1152, "height": 768,   # 16:9
    "num_frames": 121,               # 约 5 秒 @24fps
    "frame_rate": 24,
})
resp.raise_for_status()
video_id = resp.json().get("video_id") or resp.json().get("task_id")

# 步骤二 — 轮询状态直到完成
while True:
    r = requests.get(f"{BASE}/agnesapi", headers=headers,
                     params={"video_id": video_id}).json()
    if r["status"] == "completed":
        print("视频地址:", r["video_url"]); break
    if r["status"] == "failed":
        raise RuntimeError(r.get("error", "生成失败"))
    time.sleep(30)
```

## 结论

Agnes API 让每个开发者都能免费接入真实可用的视频生成能力。拿到 Key 即可从 4 个端点起步：先看 GET /v1/models 确认当前模型 ID，再 POST /v1/videos 提交任务，最后轮询取回成片。配合限速与错误处理即可快速跑通。

## Official Resources

- Official page: https://video.lichuanyang.top/zh/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top