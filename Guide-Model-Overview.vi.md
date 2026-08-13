> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Model-Overview.fa)

> ⚠️ **Trang này đã được di chuyển. Trang web chính thức hiện cung cấp nội dung này tại:** [Tổng quan mô hình video Agnes AI](https://video.lichuanyang.top/vi/api-docs)。对应 wiki 页面：[[API-Docs.vi]]。
> 🔗 **New official page:** https://video.lichuanyang.top/vi/api-docs

# Tổng quan mô hình video Agnes AI

Xem tất cả khả năng của mô hình video Agnes cùng một lúc: từ chức năng cốt lõi đến phát triển phiên bản, bài viết này là đủ

## Agnes là gì?

Agnes là một loạt các mô hình AI tạo Video miễn phí và mở, hỗ trợ nhiều chế độ như Video Vincent (Text-to-Video) và Video Tushen (Image-to-Video). Mô hình được suy luận trên đám mây và người dùng có thể nhận được video AI cấp chuyên nghiệp mà không cần card đồ họa hiệu suất cao. Agnes được thúc đẩy bởi cộng đồng nguồn mở và liên tục lặp lại. Từ video Vincent cơ bản của v1 đến tường thuật cảnh phức tạp và tường thuật đa ngôn ngữ của v3, ranh giới khả năng của nó đã được mở rộng ra bên ngoài.

## Khả năng cốt lõi

- **Text-to-Video** — Nhập mô tả văn bản và mô hình tạo ra các cảnh video tương ứng. Hỗ trợ prompt tiếng Trung và tiếng Anh, điều chỉnh được thời lượng (3-30s), độ phân giải (720p-1080p) và phong cách (điện ảnh/anime/chân thực).
- **Image-to-Video** — Tải lên một hình ảnh làm khung bắt đầu và mô hình tạo video dựa trên nội dung cùng phong cách của hình ảnh. Lý tưởng cho trình diễn sản phẩm, hoạt hình logo và các cảnh cần kiểm soát chính xác khung hình đầu.
- **Lồng tiếng AI TTS** — Tự động tạo lồng tiếng đa ngôn ngữ cho video của bạn. Hỗ trợ 22+ ngôn ngữ bao gồm tiếng Trung, tiếng Anh, tiếng Nhật, tiếng Hàn và nhiều hơn nữa. Giọng đọc tự nhiên mà không tốn thêm chi phí.
- **Phụ đề tự động** — Tự động tạo phụ đề đồng bộ thời gian dựa trên ngôn ngữ lồng tiếng. Tùy chỉnh kiểu dáng và vị trí phụ đề, hỗ trợ xuất SRT.

## Các phiên bản mô hình

| Phiên bản | Ngày phát hành | Cải tiến chính | Trạng thái |
| --- | --- | --- | --- |
| Agnes v1 | Quý 1/2024 | Text-to-video cơ bản, 3-10s, phong cách cố định | Đã lưu trữ |
| Agnes v2 | Quý 3/2024 | Thêm image-to-video, hỗ trợ đa phong cách, chọn được độ phân giải | Khả dụng |
| Agnes v3 | Quý 1/2025 | Tường thuật cảnh phức tạp, TTS đa ngôn ngữ, phụ đề tự động, mở rộng lên 30s | Khuyến nghị |

## Cách truy cập

Bạn có ba cách gọi mô hình Agnes:

- REST API trực tiếp — linh hoạt nhất, lý tưởng cho lập trình viên tích hợp vào ứng dụng của riêng mình
- Công cụ mã nguồn mở Agnes Video Generator — GUI không cần code, tạo chỉ với một cú nhấp chuột
- Nền tảng đám mây Agnes — giao diện web trực tuyến, đăng ký là dùng ngay

## Official Resources

- Official page: https://video.lichuanyang.top/vi/api-docs
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top