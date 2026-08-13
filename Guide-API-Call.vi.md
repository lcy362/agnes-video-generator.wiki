> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-API-Call.fa)

> ⚠️ **Trang này đã được di chuyển. Trang web chính thức hiện cung cấp nội dung này tại:** [Hướng dẫn API mô hình Agnes](https://video.lichuanyang.top/vi/api-docs)。对应 wiki 页面：[[API-Docs.vi]]。
> 🔗 **New official page:** https://video.lichuanyang.top/vi/api-docs

# Hướng dẫn API mô hình Agnes

Gọi trực tiếp mô hình video Agnes qua HTTP — không cần công cụ bên thứ ba, bao gồm ví dụ Python hoàn chỉnh

## Điều kiện tiên quyết

Trước khi gọi API, bạn cần:

- Một khóa API Agnes hợp lệ (lấy từ Nền tảng đám mây Agnes)
- Kiến thức cơ bản về yêu cầu HTTP (có ví dụ Python, mọi ngôn ngữ đều dùng được)

## Điểm cuối API

Xác thực — Mọi yêu cầu API đều yêu cầu xác thực Bearer Token trong header:

## Nội dung yêu cầu

Gửi yêu cầu POST với các tham số JSON sau:

| Tham số | Kiểu | Bắt buộc | Mô tả |
| --- | --- | --- | --- |
| string | string | Có | Văn bản mô tả video (tiếng Anh hoặc tiếng Trung), khuyến nghị 20-200 ký tự |
| number | string | Không | Thời lượng video tính bằng giây, mặc định 5, phạm vi 3-30 |
| string | string | Không | Độ phân giải: 720p / 1080p, mặc định 1080p |
| string | string | Không | Phong cách video: điện ảnh / anime / chân thực / trừu tượng |
| boolean | string | Không | Tạo lồng tiếng AI, mặc định false |
| string | string | Không | Ngôn ngữ lồng tiếng: zh / en / ja / ko v.v., yêu cầu narration=true |
| boolean | string | Không | Tạo phụ đề, mặc định false |

## Ví dụ Python hoàn chỉnh

Một ví dụ Python hoàn chỉnh — gửi tác vụ, thăm dò trạng thái, nhận video:

Không muốn viết code? — Tất cả các lệnh gọi API trên — xác thực, lắp ráp tham số, thăm dò trạng thái, thử lại lỗi — đều đã được Agnes Video Generator xử lý sẵn. Chỉ cần mở trình duyệt, gõ ý tưởng và tạo video bằng một cú nhấp chuột. Đây là cách đơn giản nhất để dùng mô hình video Agnes.

## Official Resources

- Official page: https://video.lichuanyang.top/vi/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top