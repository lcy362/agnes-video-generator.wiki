> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Docs.fa)

# API tạo video: sản miễn phí AI video & hình ảnh

Sử dụng hai dòng yêu cầu để chuyển văn bản thành video: Gửi nhiệm vụ → Trạng thái thăm dò → Lấy lại video. Miễn phí, không cần card đồ họa và thân thiện với nhà phát triển.

API mở Agnes (URL cơ sở là https: / /apihub.agnes-ai.com) cung cấp giao diện lập trình cho các mô hình video và hình ảnh miễn phí. Việc sử dụng điển hình là: trước tiên POST để tạo tác vụ, sau đó thăm dò trạng thái cho đến khi hoàn thành và cuối cùng tải xuống video từ video_url được trả về. Toàn bộ quá trình được chứng nhận bởi người mang, giới hạn tốc độ là 16 lần mỗi phút, nếu va vào 429, nó sẽ tự động lùi theo cấp số nhân và thử lại.

> 📖 **Official page:** [API tạo video: sản miễn phí AI video & hình ảnh](https://video.lichuanyang.top/vi/api-docs)
> 🔗 **原文链接：** https://video.lichuanyang.top/vi/api-docs

## Các điểm cuối API

| Method | Endpoint | Mô tả |
| --- | --- | --- |
| POST | /v1/videos | Tạo tác phẩm video (body: model, prompt, width/height, num_frames, frame_rate). |
| GET | /agnesapi | Kiểm tra trạng thái qua video_id: status, progress, video_url. |
| POST | /v1/images/generations | Tạo tác phẩm ảnh dùng agnes-image-2.5-flash. |
| GET | /v1/models | Danh sách mô hình văn bản, hình ảnh, video kèm id. |

## Tính năng API

- Sửa toàn bộ miễn phí, không chi cần GPU
- Một tay khóa dùng chung văn bản/hình/video
- Công việc bất đồng bộ, polling mỗi 30 giây (tối đa 15 phút)
- Prompt tiếng Việt và nhiều ngôn ngữ
- Độ phân giải, số pixel và thời lượng tùy chọn (tới 720p)
- Giới hạn 15 yêu cầu/phút và tự động backoff

## Ví dụ khởi động nhanh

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

## Kết luận

API Agnes giúp bất cứ lập trình viên nào việc đưa khả năng tạo video AI vào app với chi phí 0. Xem /v1/models, gửi POST /videos, và polling kết quả. Với hướng dẫn trên bạn bắt đầu nhanh chóng.

## Official Resources

- Official page: https://video.lichuanyang.top/vi/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top