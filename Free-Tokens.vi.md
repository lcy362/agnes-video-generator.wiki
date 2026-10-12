> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fa)

# Token miễn phí: hai cách dùng API model văn bản mà không tốn phí

Nối model miễn phí của AMD Radeon Cloud và OpenRouter vào nhà cung cấp văn bản của Agnes Video Generator và chạy kịch bản AI, prompt với chi phí bằng không

Từ v7.0.0, lớp tạo văn bản của Agnes Video Generator chấp nhận nhà cung cấp bên thứ ba. Kịch bản AI, prompt phân cảnh, tách thơ, phân đoạn bản thảo và viết lại prompt hình ảnh không còn buộc phải chạy trên model Agnes tích hợp — chúng có thể chạy trên model miễn phí do bạn tự cấu hình. Hai lựa chọn đáng dùng ngay lúc này: API model miễn phí Radeon Cloud chính thức của AMD và các model miễn phí của OpenRouter có ID kết thúc bằng `:free`.

> 📖 **Official page:** [Token miễn phí: hai cách dùng API model văn bản mà không tốn phí](https://video.lichuanyang.top/vi/guides/free-tokens)
> 🔗 **原文链接：** https://video.lichuanyang.top/vi/guides/free-tokens

## Hai lựa chọn miễn phí

### AMD Radeon Cloud — API model miễn phí chính thức của AMD

Với model văn bản, hiện chúng tôi khuyên dùng AMD Radeon Cloud — API model miễn phí chính thức của AMD. Model miễn phí của nhà cung cấp khác cũng được hỗ trợ (model trả phí vẫn chạy được nhưng không cần thiết).

- Cách lấy key: đăng nhập Token Factory và mở Public Free Model APIs (số điện thoại, email hoặc đăng nhập GitHub là đủ — không cần thẻ ngân hàng).
- Chọn giao thức tương thích OpenAI và dùng Base URL bên dưới.
- Endpoint chia sẻ miễn phí cung cấp vài model phổ biến (ví dụ DeepSeek-V4-Flash, Qwen3.8-Flash-Next, MiniCPM5-1B); một key dùng cho tất cả — xem danh sách thực tế trên trang.
- Lưu ý: endpoint chia sẻ bị giới hạn theo key và theo IP, có hạn mức mỗi ngày; phù hợp để gỡ lỗi và các tác vụ văn bản nhẹ, không dành cho API production chịu tải cao.

**Base URL (giao thức tương thích OpenAI)**: `https://developer.amd.com.cn/radeon/api/v1`

- [Lấy key tại Token Factory](https://developer.amd.com.cn/radeon/modelapis)

### OpenRouter — Cổng tổng hợp model miễn phí

OpenRouter gom model của nhiều nhà cung cấp sau một endpoint tương thích OpenAI, và phần lớn trong đó có biến thể miễn phí: nếu ID model kết thúc bằng `:free` bạn gọi được miễn phí, và một key dùng cho mọi model. Tiện khi cần nhiều model cùng lúc hoặc muốn so sánh văn phong.

- Cách lấy key: đăng ký OpenRouter (đăng nhập Google hoặc GitHub là đủ), rồi tạo API key ở trang Keys — không cần thẻ.
- Ví dụ model miễn phí: `z-ai/glm-5.2:free`, `qwen/qwen3.8-27b:free`, `google/gemma-4-31b-it:free`, `nvidia/nemotron-3-super-120b-a12b:free` và nhiều model khác; danh sách thay đổi theo thời gian nên hãy xem danh sách model miễn phí chính thức.
- Giới hạn: biến thể miễn phí có hạn mức theo phút và theo ngày, chia bậc theo tổng credit tài khoản đã mua, và tạo thêm tài khoản hay key không vượt được; nhà cung cấp thượng nguồn cũng có thể trả 429, khi đó chỉ cần thử lại.
- Cách dùng: giao thức cũng tương thích OpenAI, Base URL ở bên dưới, chỉ cần đưa id model (kèm hậu tố `:free`) vào danh sách model của nhà cung cấp.

**Base URL (giao thức tương thích OpenAI)**: `https://openrouter.ai/api/v1`

- [Tạo key tại OpenRouter](https://openrouter.ai/keys)

## Nối vào bản tự lưu trữ

1. 1. Lấy một key miễn phí từ AMD hoặc OpenRouter.
2. 2. Chạy bản tự lưu trữ 7.0.0 hoặc mới hơn (Studio web vẫn dùng model văn bản Agnes tích hợp và chưa mở nhà cung cấp bên thứ ba).
3. 3. Mở Web UI cục bộ (mặc định http://localhost:8765), vào Quản lý nhà cung cấp trong cài đặt và nhấn Thêm nhà cung cấp.
4. 4. Chọn giao thức tương thích OpenAI, dán Base URL tương ứng và key của bạn, dùng Lấy hoặc tự nhập id model; lưu lại rồi chuyển model văn bản sang model của nhà cung cấp đó.

## Lưu ý cần nhớ

- Khả năng này hiện chỉ có ở bản tự lưu trữ (v7.0.0 trở lên): Studio web vẫn dùng model văn bản Agnes tích hợp và sẽ được bổ sung sau.
- Hạn mức miễn phí có giới hạn và có thể thay đổi bất cứ lúc nào: hãy thử một tác vụ nhỏ trước rồi mới quyết định dùng hằng ngày.
- Key chỉ lưu trong máy tự lưu trữ (hoặc trình duyệt) của bạn và không tải lên site này — nhưng đừng chia sẻ key công khai.
- Model hình ảnh và video chưa có phương án miễn phí phù hợp nên chưa cấu hình được; nếu bạn biết model tốt, hãy mở GitHub Issue hoặc Discussion.

## Bắt đầu sáng tạo

Sau khi cấu hình model văn bản miễn phí, kịch bản AI, prompt phân cảnh và prompt hình ảnh đều đi qua nhà cung cấp của bạn, còn tạo video vẫn miễn phí.

- [Mở Studio web](https://video.lichuanyang.top/vi/studio)
- [Hướng dẫn tự lưu trữ](https://video.lichuanyang.top/vi/guides/self-hosting)

## Official Resources

- Official page: https://video.lichuanyang.top/vi/guides/free-tokens
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top