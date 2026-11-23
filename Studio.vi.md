> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Studio.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Studio) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Studio.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Studio.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Studio.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Studio.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Studio.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Studio.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Studio.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Studio.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Studio.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Studio.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Studio.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Studio.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Studio.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Studio.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Studio.fa)

# 'Tạo video ngắn trực tuyến miễn phí bằng AI' nghĩa là gì?

AI tạo video ngắn trực tuyến miễn phí, đây là cách chơi: không cần tải xuống phần mềm hay chỉnh sửa, bạn có thể nhập trực tiếp một đoạn văn bản sáng tạo vào trình duyệt (câu chuyện, giới thiệu sản phẩm, kịch bản truyền miệng) và AI sẽ tự động hoàn thành việc phân chia cảnh, Tạo video từng đoạn một và cuối cùng ghép nó thành một video ngắn hoàn chỉnh tại chỗ. FreeShortVideo Studio (xưởng video ngắn miễn phí) là đại diện của loại sản phẩm này: hoàn toàn miễn phí, chạy trang web thuần túy, biên kịch AI tự động chia ý tưởng thành 2-5 cảnh, mỗi cảnh tạo ra một đoạn clip 5 giây một cách độc lập và cuối cùng xuất nó trên trình duyệt Sử dụng ffmpeg.wasm để ghép và xuất cục bộ với độ phân giải thống nhất, không cần GPU hoặc thẻ tín dụng trong suốt quá trình.

> 📖 **Official page:** ['Tạo video ngắn trực tuyến miễn phí bằng AI' nghĩa là gì?](https://video.lichuanyang.top/vi/studio)
> 🔗 **原文链接：** https://video.lichuanyang.top/vi/studio

## Tạo video ngắn trực tuyến miễn phí trong 3 bước

1. **Nhập ý tưởng của bạn**

Mô tả chủ đề video trong một câu, ví dụ 'Câu chuyện chữa lành về một chú mèo hoang tìm được mái ấm giữa thành phố.' Càng cụ thể, các cảnh càng mạch lạc.
2. **AI chia phân cảnh & tạo video**

AI chia ý tưởng của bạn thành 2-5 cảnh và tạo từng clip bằng text-to-video (agnes-video-2.5-flash), mỗi clip mất khoảng 3-5 phút, với tỷ lệ 16:9, 9:16 hoặc 1:1.
3. **Ghép nối & tải xuống**

Khi mọi cảnh sẵn sàng, video được chỉnh về độ phân giải thống nhất và ghép nối cục bộ thành video ngắn cuối cùng — một cú nhấp chuột là tải xuống.

## Vì sao tạo video ngắn trực tuyến miễn phí tại đây

- **Hoàn toàn miễn phí** — Chỉ cần dùng khóa API Agnes miễn phí — không đăng ký, không thẻ tín dụng, không phí ẩn.
- **Câu chuyện nhiều cảnh** — Biên kịch AI chia ý tưởng của bạn thành 2-5 cảnh với diễn biến cốt truyện mạch lạc, tạo video ngắn hoàn chỉnh hơn.
- **Không cài đặt, không GPU** — Chạy hoàn toàn trong trình duyệt. Quá trình tạo diễn ra trên đám mây; không cần cài gì và không cần card đồ họa cao cấp.
- **Tiếp tục & danh sách tác vụ** — Dự án và tiến trình được lưu trong trình duyệt của bạn. Tác vụ bị gián đoạn có thể tiếp tục bất cứ lúc nào từ điểm dừng.
- **Tự động thử lại** — Gửi được thử lại với backoff tuyến tính khi lỗi; thăm dò tự động phục hồi, tối đa hóa tỷ lệ thành công cho từng cảnh.
- **Thân thiện video dọc** — Đầu ra dọc 9:16 khớp với TikTok, YouTube Shorts, Instagram Reels và các nền tảng video dọc khác.

## Studio Web so với gói free-short-video cục bộ

| Tính năng | FreeShortVideo Studio (Web) | free-short-video (npm / Docker cục bộ) |
| --- | --- | --- |
| Thiết lập | Không cài đặt — mở trong trình duyệt | Một dòng npm hoặc triển khai Docker |
| Nơi chạy | Tạo trên đám mây + ghép nối cục bộ trong trình duyệt | Tự lưu trữ trên máy của bạn |
| Lồng tiếng AI & phụ đề | Chưa có ở v1, đang lên kế hoạch | Lồng tiếng Edge-TTS & phụ đề tích hợp sẵn |
| Phù hợp cho | Nhà sáng tạo muốn không cần thiết lập | Lập trình viên & người tự lưu trữ |
| Chi phí | Miễn phí (mang theo khóa Agnes miễn phí) | Miễn phí & mã nguồn mở (MIT) |

## Cùng dòng sản phẩm: gói free-short-video cục bộ

FreeShortVideo Studio là phiên bản web của dòng sản phẩm free-short-video. Phiên bản cục bộ phát hành dưới dạng gói npm / ảnh Docker với lồng tiếng AI và phụ đề tích hợp sẵn, lý tưởng cho lập trình viên và nhà sáng tạo thích tự lưu trữ. Cả hai phiên bản dùng chung mô hình Agnes AI miễn phí — bổ trợ cho nhau và hoàn toàn miễn phí.

## FAQ: tạo video ngắn trực tuyến miễn phí bằng AI

**FreeShortVideo Studio có thực sự miễn phí không?**

Có, hoàn toàn miễn phí. Chỉ cần thêm khóa API Agnes miễn phí ở frontend (chỉ lưu trong trình duyệt cục bộ của bạn). Không thanh toán, không thẻ tín dụng.

**Tôi có cần cài phần mềm nào không?**

Không. Đây là công cụ thuần web — mở nó trong trình duyệt máy tính hoặc điện thoại là bắt đầu. Quá trình tạo diễn ra trên đám mây và ghép nối chạy cục bộ trong trình duyệt của bạn.

**Video tạo ra dài bao lâu?**

AI chia ý tưởng của bạn thành 2-5 cảnh, mỗi cảnh tạo clip 5 giây. Video cuối cùng dài khoảng 10-25 giây, lý tưởng cho mạng xã hội.

**Quá trình tạo mất bao lâu?**

Chia phân cảnh mất khoảng 10-20 giây; mỗi clip video mất khoảng 3-5 phút. Các cảnh được gửi tuần tự (1 lần mỗi phút) và tự động ghép nối khi hoàn tất.

**Có hỗ trợ video dọc (9:16) không?**

Có. Chọn ngang 16:9, dọc 9:16 hoặc vuông 1:1. 9:16 khớp với TikTok, YouTube Shorts, Instagram Reels và các nền tảng tương tự.

**Tôi có mất tác vụ nếu đóng trang không?**

Không. Danh sách tác vụ và tiến trình được lưu trong localStorage của trình duyệt. Mở lại trang và tiếp tục từ điểm dừng.

**Tôi có thể dùng video đã tạo cho mục đích thương mại không?**

Điều đó phụ thuộc vào điều khoản của khóa API Agnes bạn dùng. Kiểm tra phạm vi giấy phép của khóa trước khi sử dụng thương mại.

**Khác gì so với gói free-short-video cục bộ?**

Phiên bản web không cần thiết lập gì và hoạt động ngay; phiên bản npm / Docker cục bộ bổ sung lồng tiếng AI và phụ đề để tự lưu trữ. Cả hai dùng chung mô hình Agnes AI miễn phí.

## Official Resources

- Official page: https://video.lichuanyang.top/vi/studio
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top