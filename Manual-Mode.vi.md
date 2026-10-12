> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fa)

# Hướng dẫn chế độ thủ công

Tạm dừng tại điểm kiểm tra để xem xét hoặc tinh chỉnh sản phẩm — tự động cho cảm hứng, thủ công cho đầu ra chính xác.

Agnes Video Generator hiện có Chế độ thủ công: Chế độ tự động chạy toàn bộ pipeline trong một lần, lý tưởng cho «đưa ý tưởng và tạo theo cảm hứng». Chế độ thủ công tạm dừng tại các điểm kiểm tra bạn chọn, cho phép xác nhận, sửa đổi hoặc tạo lại sản phẩm trung gian — lý tưởng cho công việc có mục tiêu rõ ràng và bạn có thể giao sản phẩm cho AI ngoài mạnh hơn hoặc công cụ khác để cải thiện kết quả.

> 📖 **Official page:** [Hướng dẫn chế độ thủ công](https://video.lichuanyang.top/vi/guides/manual-mode)
> 🔗 **原文链接：** https://video.lichuanyang.top/vi/guides/manual-mode

## Chế độ tự động vs chế độ thủ công

Hai chế độ dùng chung một pipeline — khác biệt duy nhất là có dừng lại để kiểm tra hay không:

### Chế độ tự động — vibe video generating

Nhập ý tưởng và toàn bộ pipeline chạy một lần: storyboard → tham chiếu → clip → lồng tiếng → phụ đề → bản cuối, không cần can thiệp.

- Tốt nhất cho tạo video theo cảm hứng từ ý tưởng (vibe video generating)
- Không cần thao tác, đầu ra một cú nhấp
- Kết quả có phần ngẫu nhiên — tuyệt vời để khám phá ý tưởng

### Chế độ thủ công — precise output

Tạm dừng tại điểm kiểm tra để xác nhận hoặc tinh chỉnh từng sản phẩm. Chỉnh storyboard, trau chuốt lời thoại, sửa phụ đề, tinh chỉnh clip — hoặc giao sản phẩm cho AI ngoài mạnh hơn rồi nạp lại kết quả.

- Tốt nhất cho kỳ vọng đầu ra rõ ràng
- Mọi giai đoạn có thể xem trước, sửa đổi hoặc tạo lại
- Kết hợp AI ngoài mạnh hơn / ffmpeg / PIL

## Chế độ thủ công tạm dừng ở đâu

Điểm tạm dừng khác nhau theo loại tác vụ: video dài sáng tạo (creative) hỗ trợ điểm kiểm tra chi tiết — mọi giai đoạn tạo ra sản phẩm đều có thể tạm dừng; bản thảo, thơ, người dẫn và các loại khác dùng điểm tiêu chuẩn. Đánh dấu các điểm mong muốn khi tạo tác vụ:

### Điểm kiểm tra chi tiết (Video sáng tạo)

- **Phân tích ảnh image_analysis** — Phân tích ảnh tham chiếu và ảnh cuối
- **Câu chuyện story** — Tạo cốt truyện
- **Kịch bản script** — Tạo storyboard và lời thoại
- **Tham chiếu nhân vật character_ref** — Tạo ảnh tham chiếu nhân vật
- **Prompt ảnh cuối end_frame_prompts** — Tạo prompt ảnh cuối cho từng cảnh
- **Ảnh cuối end_frame_gen** — Tạo trước ảnh cuối
- **Clip video videos** — Xem trước và tinh chỉnh clip của từng cảnh
- **Lồng tiếng audio** — Nghe lồng tiếng; trau chuốt lời thoại trước khi tổng hợp lại nếu cần
- **Phụ đề subtitle** — Kiểm tra thời gian và ngắt dòng
- **Bản cuối final** — Xác nhận video cuối đã ghép

### Điểm kiểm tra tiêu chuẩn (Bản thảo / Thơ / Người dẫn)

- **Storyboard scenes** — Xem xét hoặc tối ưu kịch bản, mô tả hình ảnh và lời thoại
- **Tham chiếu references** — Kiểm tra ảnh tham chiếu nhân vật (người dẫn)
- **Clip video videos** — Xem trước và tinh chỉnh clip của từng cảnh
- **Lồng tiếng audio** — Nghe lồng tiếng; trau chuốt lời thoại trước khi tổng hợp lại nếu cần
- **Phụ đề subtitle** — Kiểm tra thời gian và ngắt dòng
- **Bản cuối final** — Xác nhận video cuối đã ghép

## Bốn cách xử lý một sản phẩm

Khi tạm dừng, chọn một cách để xử lý sản phẩm hiện tại:

- **🤖 AI sửa giúp tôi** — Nhập yêu cầu thay đổi (ví dụ «làm cảnh 2 điện ảnh hơn»), mô hình sửa trực tiếp, xem diff rồi áp dụng.
- **✏️ Tôi tự sửa** — Sao chép đường dẫn sản phẩm, chỉnh sửa cục bộ (JSON / phụ đề / ảnh / video), rồi bấm «đã sửa, tiếp tục».
- **🤝 Tác nhân bên ngoài** — Sao chép prompt hợp tác cho tác nhân cục bộ mạnh hơn (ví dụ TraeCode / CodeBuddy CLI), nạp lại kết quả và tiếp tục.
- **💻 Trình chỉnh sửa trực tuyến** — Chỉnh sửa sản phẩm văn bản (kịch bản / lời thoại / phụ đề) trực tiếp trong trình soạn thảo, so sánh với bản gốc bất cứ lúc nào, lưu và tiếp tục.

## Chỉ các bước bị ảnh hưởng chạy lại

Sau khi sửa, hệ thống chạy lại chính xác theo đồ thị phụ thuộc sản phẩm: đổi lời thoại → chỉ lồng tiếng/phụ đề/bản cuối; đổi mô tả hình ảnh → chỉ tham chiếu/video/bản cuối. Sản phẩm không bị ảnh hưởng được giữ nguyên.

## Chuyển đổi bất cứ lúc nào

Tác vụ tự động chuyển sang thủ công trong một cú nhấp (tạm dừng tại điểm an toàn kế tiếp); tác vụ thủ công đang tạm dừng có thể quay về tự động (xóa điểm tạm dừng và chạy đến khi hoàn tất ngay).

## Chọn thế nào: tự động hay thủ công?

Không có một câu trả lời duy nhất — hãy chọn điều phù hợp:

- Đầu ra nhanh và khám phá ý tưởng → chế độ tự động, tạo theo cảm hứng
- Kỳ vọng hình ảnh / phong cách / giọng nói rõ ràng → chế độ thủ công, tinh chỉnh từng sản phẩm
- Kết quả vượt mức mặc định của mô hình → chế độ thủ công + AI ngoài mạnh hơn hoặc công cụ

## Điểm tạm dừng mặc định

Điểm tạm dừng mặc định được điền tự động theo loại tác vụ khi tạo (thêm/bớt được; điểm không chọn sẽ tự động qua):

- Video sáng tạo: câu chuyện, kịch bản, tham chiếu nhân vật, clip, phụ đề
- Bản thảo / Thơ: storyboard, clip, phụ đề
- Người dẫn: storyboard, clip

## Nơi không hỗ trợ chế độ thủ công

Loại văn bản-thành-video đơn giản (một cảnh quay) và hình ảnh đơn giản không hỗ trợ chế độ thủ công (sản phẩm chỉ được liệt kê sau khi hoàn tất).

## Tái sử dụng Skills của bạn

Càng làm việc ở Chế độ thủ công, prompt, kịch bản và quy trình của bạn càng lặp lại. Hãy gói chúng thành các Skill tái sử dụng để quy trình và thói quen của bạn áp dụng được với mọi agent hoặc công cụ AI.

Flint — trình quản lý Skills AI mã nguồn mở, ưu tiên cục bộ của cùng tác giả — tập trung, gắn thẻ, khử trùng lặp và triển khai Skills của bạn vào mọi thư mục agent hoặc dự án qua symlink/sao chép. Tệp của bạn, tài sản của bạn — không bao giờ bị khóa.

- [Khám phá Flint trên GitHub](https://github.com/lcy362/flint)

## Bắt đầu sáng tạo

Demo trực tuyến dùng chế độ tự động; chế độ thủ công là tính năng desktop — tải về và chọn «Thủ công» khi tạo tác vụ để trải nghiệm tạm dừng tại điểm kiểm tra.

- [Mở demo trực tuyến](https://video.lichuanyang.top/vi/demo)
- [Tải bản desktop](https://github.com/lcy362/agnes-video-generator)

## Official Resources

- Official page: https://video.lichuanyang.top/vi/guides/manual-mode
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top