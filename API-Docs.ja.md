> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fa)

# 動画生成 API：無料のAI動画・画像生成API

2 行のリクエストを使用してテキストをビデオに変換します。タスクの送信 → ステータスのポーリング → ビデオの取得。無料、ビデオカード不要、開発者に優しい。

Agnes オープン API (ベース URL は https://apihub.agnes-ai.com) は、无料のビデオおよび画像モデルのプログラミング インターフェイスを提供します。典型的な使い方は、まず POST でタスクを作成し、完了するまでステータスをポーリングし、最後に返された video_url からスライスをダウンロードすることです。全過程Bearer認証、制限速度は毎分16回、429にぶつかると自動的に指数関数的に後退して再試行する。

> 📖 **Official page:** [動画生成 API：無料のAI動画・画像生成API](https://video.lichuanyang.top/ja/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/ja/api-docs

## APIエンドポイント

| Method | Endpoint | 説明 |
| --- | --- | --- |
| POST | /v1/videos | 動画生成タスクを作成。Body: model（agnes-video-2.5-flash）、prompt、width/height、num_frames、frame_rate。タスクIDを返します。 |
| GET | /agnesapi | video_id でタスクをポーリング。status（pending/completed/failed）、progress、完了時はvideo_url。 |
| POST | /v1/images/generations | agnes-image-2.5-flash で画像生成タスクを作成。prompt と size を指定。 |
| GET | /v1/models | 利用可能なテキスト・画像・動画モデルと model_id を一覧表示。 |

## API機能

- 完全無料、GPU不要
- テキスト・画像・動画を一つのキーで利用
- 非同期タスクを約30秒間隔でポーリング（最大15分）
- 日本語など多言語のプロンプト対応
- 解像度・フレーム数・再生時間を選択（最大720p）
- 毎分16回のリスク上限と自動バックオフ

## クイックスタート例

```python
# Step 1 — create a video job
import requests, time

API_KEY = "your-api-key"   # get it free at platform.agnes-ai.com
BASE = "https://apihub.agnes-ai.com"

headers = {"Authorization": f"Bearer {API_KEY}"}
resp = requests.post(f"{BASE}/v1/videos", headers=headers, json={
    "model": "agnes-video-2.5-flash",
    "prompt": "A white fox walking in a misty bamboo grove at dawn",
    "width": 1152, "height": 768,   # 16:9
    "num_frames": 121,              # ~5s @24fps
    "frame_rate": 24,
})
resp.raise_for_status()
video_id = resp.json().get("video_id") or resp.json().get("task_id")

# Step 2 — poll the task until done
while True:
    r = requests.get(f"{BASE}/agnesapi", headers=headers,
                     params={"video_id": video_id}).json()
    if r["status"] == "completed":
        print("Video URL:", r["video_url"]); break
    if r["status"] == "failed":
        raise RuntimeError(r.get("error", "generation failed"))
    time.sleep(30)
```

## まとめ

Agnes API なら無料で本物の動画生成をアプリに組み込めます。GET /v1/models で model id を確認、POST /v1/videos でタスク送信、ポーリングで獲得。上記のヘッダ手順で素早く始められます。

## Official Resources

- Official page: https://video.lichuanyang.top/ja/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top