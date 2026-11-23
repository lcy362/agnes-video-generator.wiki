> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fa)

# 영상 생성 API: 무료 AI 영상·이미지 API

두 줄의 요청을 사용하여 텍스트를 비디오로 변환합니다. 작업 제출 → 상태 폴링 → 비디오 검색. 무료, 그래픽 카드 없음, 개발자에게 친화적입니다.

Agnes 오픈 API(기본 URL은 https://apihub.agnes-ai.com)는 무료 비디오 및 이미지 모델을 위한 프로그래밍 인터페이스를 제공합니다. 일반적인 사용법은 다음과 같습니다. 먼저 작업을 작성한 다음 완료될 때까지 상태를 폴링한 다음 마지막으로 반환된 video_url에서 슬라이스로 다운로드합니다. 전체 과정 Bearer 인증, 제한 속도 분당 16회, 429에 부딪히면 자동으로 기하급수적으로 회피하여 다시 시도합니다.

> 📖 **Official page:** [영상 생성 API: 무료 AI 영상·이미지 API](https://video.lichuanyang.top/ko/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/ko/api-docs

## API 엔드포인트

| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | /v1/videos | 영상 생성 작업을 생성합니다. Body: model(agnes-video-2.5-flash), prompt, width/height, num_frames, frame_rate. 작업 id를 반환합니다. |
| GET | /agnesapi | video_id로 작업 상태를 폴링. status(pending/completed/failed), progress, 완료 시 video_url을 반환합니다. |
| POST | /v1/images/generations | agnes-image-2.5-flash 모델로 이미지 생성 작업을 만듭니다. prompt와 size 지정. |
| GET | /v1/models | 사용 가능한 텍스트·이미지·영상 모델과 model_id 목록을 반환합니다. |

## API 기능

- 완전 무료, GPU 불필요
- 텍스트·이미지·영상을 하나의 키로 사용
- 비동기 작업을 약 30초 간격으로 폴링(최대 15분)
- 한국어 등 다국어 프롬프트 지원
- 해상도·프레임·길이 선택 가능(최대 720p)
- 분당 16회 제한과 자동 지수 백오프

## 빠른 시작 예제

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

## 결론

Agnes API를 쓰면 실제 영상 생성 기능을 무료로 앱에 넣을 수 있습니다. GET /v1/models로 model id를 확인하고, POST /v1/videos로 작업을 제출한 뒤 폴링하면 됩니다. 위의 제한 설정으로 빠르게 시작하세요.

## Official Resources

- Official page: https://video.lichuanyang.top/ko/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top