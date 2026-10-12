> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Để trợ lý AI vận hành dự án này

Từ "trợ lý đọc dự án" đến "một bộ kỹ năng trong mọi trợ lý" — ba cấp độ

Dự án này kèm AGENTS.md viết cho trợ lý lập trình AI: chỉ cần đọc tài liệu đó, trợ lý có thể cài dự án, tạo video và tìm ra vì sao một lần chạy thất bại. Muốn bỏ qua bước "học trước"? Hãy cài bộ kỹ năng. Bạn dùng nhiều trợ lý? Có cấp độ thứ ba.

> 📖 **Official page:** [Để trợ lý AI vận hành dự án này](https://video.lichuanyang.top/vi/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/vi/guides/agent-skills

## Ba cấp độ

### 1. Cấp độ 1: hướng trợ lý tới kho này

Kho có AGENTS.md gồm yêu cầu môi trường, danh sách kiểm tra triển khai bốn lớp và quy ước chung (tiền tố log, mô hình thử lại, quy tắc i18n). Hãy clone rồi đưa câu dưới đây cho trợ lý.

> Đọc AGENTS.md trong dự án này, cài phụ thuộc, cấu hình khóa API rồi khởi động máy chủ.

> Chạy kiểm tra xác minh triển khai.

Hạn chế: AGENTS.md nằm trong kho nên trợ lý phải đọc được nó — và tài liệu này bao gồm cả sửa mã lẫn vận hành.

### 2. Cấp độ 2: cài bộ kỹ năng

Bộ kỹ năng gói các thao tác thường ngày thành ba kỹ năng dùng ngay, để trợ lý không phải tự tìm hiểu dự án. Chúng chỉ gồm tài liệu và script nhỏ — không có mã dịch vụ, và không có khóa nào đi qua.

**Ba kỹ năng**

- Sử dụng: triển khai, chọn chế độ, gửi và theo dõi tác vụ, sửa sản phẩm tại điểm kiểm tra của chế độ thủ công
- Khắc phục: tìm nguyên nhân thật sự của lỗi và liệu có đáng sửa
- Đóng góp: sửa mã và đưa PR qua CI

**Khuyến nghị: cài bằng flint**

flint là trình quản lý kỹ năng mã nguồn mở, ưu tiên cục bộ: giữ kỹ năng ở một nơi, đăng ký một lần rồi phân phối tới mọi thư mục trợ lý hoặc dự án. Nó chỉ đọc nguồn cục bộ và không clone thay bạn — nguồn bạn đăng ký chính là thư mục đã clone ở trên. Miễn phí và mã nguồn mở, rất mong bạn Star.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory
```

**Hoặc: sao chép thủ công (không cần flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

Chính các kỹ năng đó chỉ là thư mục thường — chép vào .agents/skills/ của dự án (trợ lý nào đọc thư mục đó đều dùng được). Cái giá: lặp lại cho mỗi dự án và mỗi trợ lý mới.

**Sau khi cài, hãy yêu cầu kết quả**

- Tác vụ của tôi thất bại — tìm nguyên nhân và cho biết có đáng sửa không.
- Video sáng tạo ra không có tiếng. Tôi cần lời đọc và phụ đề — hãy thiết lập và chạy.
- Lấy tác vụ đã xong của tôi, cải thiện prompt phân cảnh rồi chỉ tạo lại phần bị ảnh hưởng.

- [Kho kỹ năng](https://github.com/lcy362/agnes-video-generator-skills)
- [Hướng dẫn đầy đủ (tài liệu trong kho)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### 3. Cấp độ 3: một bộ kỹ năng, mọi trợ lý

Nếu bạn dùng nhiều trợ lý, hãy đăng ký kho kỹ năng một lần trong flint — trình quản lý kỹ năng ưu tiên cục bộ: nó liên kết hoặc sao chép kỹ năng vào mọi thư mục trợ lý và dự án bạn dùng. Mọi thứ chạy cục bộ — không đám mây, không tài khoản, không telemetry.

- [Flint](https://github.com/lcy362/flint)

## Nơi trợ lý giúp nhiều nhất: chế độ thủ công

Chế độ thủ công tạm dừng luồng tại một điểm kiểm tra: trợ lý đọc manifest sản phẩm, sửa tệp tại chỗ, hiển thị các bước sau sẽ chạy lại rồi xác nhận. "Trau chuốt lời đọc" trở thành một yêu cầu duy nhất.

- [Hướng dẫn chế độ thủ công](https://video.lichuanyang.top/vi/guides/manual-mode)

## Khác biệt giữa ba thứ

- AGENTS.md — để sửa mã của dự án này
- Bộ kỹ năng — để vận hành dự án này
- Trang này — bản tóm tắt có thẩm quyền mà website dẫn chiếu

## Bắt đầu ngay

Không bắt buộc phải có trợ lý: Studio web không cần cài đặt, và bản tự lưu trữ đầy đủ tính năng nhất.

- [Hướng dẫn tự lưu trữ](https://video.lichuanyang.top/vi/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/vi/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/vi/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top