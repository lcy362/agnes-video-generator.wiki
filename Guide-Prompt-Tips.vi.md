> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Guide-Prompt-Tips.fa)

# Cách viết Prompt cho năm chế độ

Văn bản→video, video dài sáng tạo, video bản thảo, video thơ, người dẫn chương trình — cách viết từng chế độ

Trước khi viết lời nhắc nhở, hãy suy nghĩ xem bạn muốn sử dụng chế độ nào: video Vincent (mô tả đơn đoạn, cũng có thể đính kèm hình ảnh tham khảo để khóa chủ thể), video dài sáng tạo (mạch truyện + danh sách cảnh), video dài bản thảo (toàn bộ bản thảo được tự động chia thành đoạn), video thơ (chia bài thơ gốc từng câu để tạo ra hình ảnh) hoặc phát sóng bằng miệng kỹ thuật số (tham khảo hình ảnh + bản thảo bằng miệng, lồng tiếng và phụ đề được tạo tự động, xem "Tường thuật và phụ đề" để biết chi tiết). Mỗi phương pháp viết của năm chế độ đều có trọng tâm riêng, chúng tôi sẽ thảo luận từng cái một bên dưới. Tất cả các chế độ đều tuân theo cùng một bộ giới hạn: khoảng 16 yêu cầu/phút, tối đa 720p và tối đa 4–12 giây cho một cảnh quay.

> 📖 **Official page:** [Cách viết Prompt cho năm chế độ](https://video.lichuanyang.top/vi/guides/prompt-tips)
> 🔗 **原文链接：** https://video.lichuanyang.top/vi/guides/prompt-tips

## Năm chế độ, năm cách viết

Mỗi chế độ nhấn mạnh một trọng tâm khác nhau.

| Mode | What to write | Try an example |
| --- | --- | --- |
| Văn bản→video (một đoạn) | Một đoạn mô tả trực tiếp hình ảnh: chủ thể, hành động, bối cảnh, ánh sáng. Viết như lời thuyết minh, chỉ dùng từ có thể vẽ thành hình. Để khóa chủ thể, bạn có thể đính kèm ảnh tham chiếu (ảnh→video). | Ví dụ: văn bản đơn giản |
| Video dài sáng tạo (nhiều cảnh) | Đưa cốt truyện một câu + danh sách cảnh cho từng phân cảnh: thời gian, nơi chốn, nhân vật, hành động, không khí. Model dựng từng cảnh rồi nối lại. | Ví dụ: video dài sáng tạo |
| Video bản thảo (dài) | Dán toàn bộ bài viết hoặc bản thảo: AI chia theo thời gian đọc, tạo hình ảnh cho từng phần, rồi thêm lồng tiếng và phụ đề thống nhất trước khi ghép. Hợp cho video giải thích và nội dung khóa học. | Ví dụ: video bản thảo |
| Video thơ | Nhập một bài thơ, AI chia từng câu: câu thơ gốc được đọc và phụ đề, hình ảnh được tạo theo ý từng câu rồi ghép thành phim ngắn đậm chất thơ. Thích hợp cho thơ cổ và hoạt hình theo ý thơ. | Ví dụ: video thơ |
| Người dẫn chương trình | Chân dung tham chiếu + kịch bản đọc. Gương mặt do ảnh quyết định, giọng điệu do kịch bản; lồng tiếng và phụ đề tự động. Hợp thuyết minh, giảng dạy, giới thiệu sản phẩm. | Ví dụ: người dẫn chương trình |

## Điểm chung khi viết prompt

**Viết cụ thể**

Biến từ trừu tượng thành hình ảnh có thể vẽ. Không nói «cô gái xinh đẹp», mà nói «cô gái váy đỏ xoay nhẹ trên sân ga đẫm mưa».

**Một câu một cảnh**

Tách cảnh và nhịp bằng dấu chấm, chấm phẩy; một câu một hành động. Đừng dồn ba sự kiện vào một câu.

**Nêu rõ ánh sáng và máy quay**

Ghi nguồn sáng, tương phản, độ sâu trường ảnh, góc máy (ánh sáng ấm, độ sâu nông, máy cầm tay). Ánh sáng đúng thì chất lượng tăng rõ rệt.

**Đặt một câu định phong cách**

Mở đầu bằng một câu khóa toàn bộ phong cách: «neon cyberpunk», «tranh thủy mặc». Phong cách ổn định giúp các cảnh sau khớp nhau.

## Sai lầm thường gặp

- **Một prompt chất nhiều cảnh** — «nổ+đuổi+ tình» trong một câu — model chọn ngẫu nhiên và hình ảnh vỡ. Viết từng cảnh một.
- **Chỉ viết tính từ** — «đẹp, ấn tượng» là nhận xét, không phải chỉ dẫn. Hãy chuyển thành ánh sáng, bố cục, hành động và khung hình.
- **Quên sự nhất quán của chủ thể** — Khuôn mặt nhân vật thay đổi giữa các cảnh là vì chủ thể chưa được khóa. Hãy dùng ảnh tham chiếu hoặc lặp lại các đặc điểm.

## Thử ngay trong Demo

Viết một câu theo gợi ý và dán vào Demo để tạo video ngay. Miễn phí.

- [Phiên bản Web](https://video.lichuanyang.top/vi/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/vi/guides/prompt-tips
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top