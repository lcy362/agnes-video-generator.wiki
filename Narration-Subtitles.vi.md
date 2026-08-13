> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Narration-Subtitles.fa)

# Lồng tiếng & Phụ đề: Thêm giọng nói vào video AI

Chế độ người dẫn tự có TTS và đồng bộ khẩu hình; văn bản-tạo-video thông thường cần bạn tự thêm lồng tiếng và phụ đề.

Câu hỏi phổ biến khi mới bắt đầu: video do AI tạo ra có sẵn lời thuyết minh không? Tôi có cần tự thêm phụ đề không? Câu trả lời phụ thuộc vào chế độ tạo bạn dùng. Chế độ người dẫn sẽ tự tạo giọng nói và đồng bộ khẩu hình ngay trong mô hình. Còn văn bản-tạo-video thông thường chỉ cho hình ảnh — không lời thuyết minh, không phụ đề. Hướng dẫn này giải thích cả hai trường hợp và nơi để thêm phụ đề.

> 📖 **Official page:** [Lồng tiếng & Phụ đề: Thêm giọng nói vào video AI](https://video.lichuanyang.top/vi/guides/narration-subtitles)
> 🔗 **原文链接：** https://video.lichuanyang.top/vi/guides/narration-subtitles

## Chế độ người dẫn: một ảnh tham chiếu là đủ để có video presenter có lời thuyết minh

Chế độ người dẫn chỉ cần một ảnh tham chiếu người ảo là có thể tạo video một người nói chuyện. Lời thuyết minh được tạo tự động bởi TTS tích hợp sẵn, và đồng bộ khẩu hình được xử lý ngay trong mô hình — không cần thu âm thêm hay căn chỉnh thủ công. Lưu ý: các cảnh nhiều nhân vật và thư viện chuyển động nâng cao nằm trên nền tảng bên ngoài như HeyGen, Synthesia hoặc D-ID, không thuộc chế độ người dẫn ở đây.

> 💡 Mẹo: một ảnh người dẫn cộng TTS tích hợp là đủ — không cần công cụ giọng nói bổ sung.

## Văn bản-tạo-video thông thường: không lồng tiếng mặc định

Nếu bạn chỉ chuyển prompt văn bản thành video và không có ai nói trong khung hình, kết quả không có giọng tự tạo cũng không có phụ đề. Bạn chỉ nhận được hình ảnh sạch, và tự xử lý lời thuyết minh cùng phụ đề trong công cụ chỉnh sửa. Cũng lưu ý giới hạn tạo: tối đa 15–20 giây mỗi clip, độ phân giải 720p, và giới hạn tốc độ 16 yêu cầu mỗi phút.

## Thêm phụ đề như thế nào?

Clip văn bản-tạo-video thông thường không có phụ đề: hãy thêm phụ đề sau khi xuất bằng trình chỉnh sửa như CapCut, Premiere hoặc tương tự. Nếu muốn phụ đề có sẵn, hãy chuyển sang chế độ người dẫn — video từ chế độ này đi kèm phụ đề đồng bộ với lời thuyết minh.

## Thử ngay trong demo

Demo và Studio trực tuyến đều có lối vào chế độ người dẫn, và /api-docs mở toàn bộ API. Tạo video presenter có lời thuyết minh từ một ảnh ngay bây giờ.

- [Dùng thử Demo](https://video.lichuanyang.top/vi/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/vi/guides/narration-subtitles
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top