> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# Lấy khóa API Agnes AI miễn phí — Hướng dẫn hoàn chỉnh

Mọi khả năng AI của Agnes Video Generator đều chạy bằng Agnes API miễn phí. Đăng ký trong 3 phút, cấu hình theo ba cách, bắt đầu tạo video AI với chi phí bằng không.

> 📖 **Official page:** [Lấy khóa API Agnes AI miễn phí — Hướng dẫn hoàn chỉnh](https://video.lichuanyang.top/vi/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/vi/guides/api-key

## Cách lấy khóa

1. **Mở trang đăng ký**

Đến platform.agnes-ai.com và đăng ký bằng email — hoàn toàn miễn phí, không cần thẻ tín dụng.
2. **Mở quản lý khóa**

Sau khi đăng nhập, tìm 'API Key' hoặc 'Quản lý khóa' trong bảng điều khiển.
3. **Tạo và sao chép khóa của bạn**

Nhấn tạo, rồi sao chép khóa API của bạn — một chuỗi dài gồm chữ và số. Lưu nó ở nơi an toàn.
4. **Bắt đầu dùng miễn phí**

Dán khóa vào Web UI hoặc đặt làm biến môi trường, và bắt đầu tạo video miễn phí không giới hạn. (tối đa 16 yêu cầu API/phút)

## Ba cách cấu hình

Chọn bất kỳ một cách — người mới nên bắt đầu với cách 1.

### Cách 1: Dán vào Web UI (khuyến nghị cho người mới)

Sau khi dịch vụ khởi động, mở http://localhost:8765, dán khóa vào ô nhập ở đầu trang và lưu — có hiệu lực ngay lập tức.


### Cách 2: Biến môi trường AGNES_API_KEY

Tốt nhất cho triển khai Docker và máy chủ — khóa không bao giờ lộ trong giao diện.

```bash
export AGNES_API_KEY="your-api-key"
# Hoặc đặt trước lệnh khởi động:
AGNES_API_KEY=your-api-key ./start.sh
```

### Cách 3: Đặt qua API

Tương đương với việc điền vào Web UI — phù hợp cho cấu hình qua script.

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## Cách xác minh khóa hoạt động

- Lưu lại và bắt đầu tạo — nếu khóa sai, quá trình tạo trả về lỗi 401.
- Đừng sao chép khoảng trắng thừa quanh khóa; một khoảng trắng lạc chỗ cũng làm hỏng xác thực.

## Nơi bạn có thể dùng khóa

- Demo trực tuyến trên website chính thức (không cần cài đặt — dán khóa là chạy)
- Agnes Video Generator triển khai cục bộ (xem hướng dẫn tự lưu trữ)
- Studio dựa trên web (lắp ráp các cảnh ngay trong trình duyệt)
- Gọi trực tiếp API Agnes (xem tài liệu API và hướng dẫn gọi)

## Xong trong 3 phút — bắt đầu sáng tạo ngay

Cách nhanh nhất để dùng thử khi đã có khóa là demo trực tuyến chính thức — không cần cài phần mềm.

[Mở demo trực tuyến →](https://video.lichuanyang.top/vi/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/vi/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top