> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fa)

# Hướng dẫn tự lưu trữ — Chạy trình tạo video AI miễn phí, 4 cách

Chạy Agnes Video Generator trên máy tính hoặc máy chủ của riêng bạn: thủ công, Docker, npm hoặc AI Agent — chọn một trong bốn cách, hoàn toàn miễn phí, không cần GPU.

> 📖 **Official page:** [Hướng dẫn tự lưu trữ — Chạy trình tạo video AI miễn phí, 4 cách](https://video.lichuanyang.top/vi/guides/self-hosting)
> 🔗 **原文链接：** https://video.lichuanyang.top/vi/guides/self-hosting

## Yêu cầu môi trường

Đảm bảo máy của bạn đáp ứng các yêu cầu sau trước khi triển khai (bỏ qua nếu chọn Docker — ảnh đã đóng gói mọi thứ):

- Python 3.10+ (bắt buộc cho cách thủ công và npm)
- ffmpeg (chỉ cách thủ công; Docker và npm đã đóng gói sẵn)
- Node.js 18+ (chỉ cách npm)
- Git (để clone kho)
- Không cần GPU, không cần RAM lớn — mọi tính toán AI diễn ra trên đám mây, một laptop thường là đủ

## Bốn phương pháp triển khai

Chọn bất kỳ một trong bốn và dịch vụ sẽ khởi động; mở http://localhost:8765 trong trình duyệt.

### Phương pháp A: Triển khai thủ công (start.sh)

Cách truyền thống nhất — tuyệt vời nếu bạn muốn thấy từng bước những gì đang diễn ra.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
./start.sh
```

Script tự động tạo môi trường ảo, cài đặt các phụ thuộc và mở trình duyệt. Khởi động thủ công: python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python server.py

### Phương pháp B: Triển khai Docker

Không cần cài Python hay ffmpeg — một lệnh là khởi động; ảnh được phát hành lên cả GHCR và Docker Hub cho linux/amd64 và linux/arm64.

```bash
docker run -d -p 8765:8765 \
  -e AGNES_API_KEY=<your-api-key> \
  -v ~/agnes-data/working:/app/.working_dir \
  -v ~/agnes-data/config:/app/.agnes_config \
  ghcr.io/lcy362/free-short-video:latest
```

Người dùng Docker Hub: thay tên ảnh bằng lcy362/free-short-video:latest. Luôn gắn cả hai thư mục dữ liệu, nếu không video và cài đặt của bạn sẽ mất khi container được tạo lại. Trong PowerShell, thay dấu gạch chéo tiếp dòng \ bằng dấu backtick `.

### Phương pháp C: Triển khai npm (CLI)

Một lệnh khởi động toàn bộ dịch vụ — không cần clone, không cần thiết lập môi trường thủ công, ffmpeg tự động đóng gói.

```bash
npx free-short-video
# Hoặc cài toàn cục và chạy: free-short-video (tên tắt: fsv)
AGNES_API_KEY=<your-api-key> npx free-short-video
```

Các tùy chọn: --port <n> để đổi cổng, --host 0.0.0.0 cho truy cập mạng LAN, --no-open để không tự mở trình duyệt. Lần chạy đầu tạo môi trường ảo và cài đặt các phụ thuộc tự động.

### Phương pháp D: Triển khai với trợ lý AI Agent

Dự án được thiết kế cho trợ lý lập trình AI — để một Agent lo việc triển khai cho bạn.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
# Sau đó bảo agent AI của bạn:
"Đọc AGENTS.md của dự án này, cài đặt các phụ thuộc, cấu hình khóa API và khởi động dịch vụ."
```

Dự án kèm hướng dẫn triển khai AGENTS.md với danh sách kiểm tra xác minh bốn lớp mà Agent chạy qua và báo cáo.

## Cách xác minh triển khai

- Trình duyệt mở (hoặc bạn truy cập) http://localhost:8765 — thấy giao diện Agnes Video Generator nghĩa là thành công
- Dán khóa API miễn phí của bạn vào đầu trang và bắt đầu tạo
- Tham chiếu thời gian: video đơn giản ≈ 1–3 phút, video sáng tạo dài (5 cảnh) ≈ 10–20 phút

## Mẹo sử dụng

- Tiếp tục: sau khi bị gián đoạn, khởi động lại dịch vụ và nhấn 'Tiếp tục' trên tác vụ chưa hoàn thành trong danh sách tác vụ
- Thư mục đầu ra: mọi tác phẩm nằm trong .working_dir/{timestamp}_{task_id}/; final_video.mp4 là video cuối cùng (có lồng tiếng và phụ đề)
- Cổng bị chiếm: nếu cổng 8765 đã được dùng, chạy lsof -ti:8765 | xargs kill trên macOS/Linux; trên Windows dùng netstat -ano | findstr :8765 để tìm PID, rồi taskkill
- Có giới hạn tốc độ 16 lần gọi API mỗi phút — điều này giữ dịch vụ miễn phí; không phải máy tính của bạn chậm

## Không muốn cài đặt?

Mở website chính thức và dùng thử trực tuyến miễn phí — không cần cài đặt gì.

[Dùng thử trực tuyến →](https://video.lichuanyang.top)

## Official Resources

- Official page: https://video.lichuanyang.top/vi/guides/self-hosting
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top