> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Để trợ lý AI vận hành dự án này

Cài một skill, sau đó chỉ cần nói kết quả bạn muốn

Skill này độc lập — nó tự cài dịch vụ, tự tạo video và tự tìm nguyên nhân lỗi; dự án này chỉ là cỗ máy nó điều khiển. Bạn không cần clone kho này hay nhớ bất kỳ lệnh nào.

> 📖 **Official page:** [Để trợ lý AI vận hành dự án này](https://video.lichuanyang.top/vi/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/vi/guides/agent-skills

## Nó làm gì: một vòng lặp

- Cài: dò môi trường, xin đồng ý, đặt dịch vụ vào `~/.agnes-video`, khởi động và xác minh
- Tạo: chọn pipeline, nhận khóa API an toàn, gửi tác vụ và báo tiến độ
- Giao: chép tệp vào thư mục đầu ra và báo đường dẫn, thời lượng, độ phân giải
- Chẩn đoán: khi lỗi, thu thập bằng chứng và phân loại là cấu hình, năng lực upstream hay lỗi thật
- Sửa: sau khi bạn đồng ý, sửa lỗi nhỏ, chạy kiểm tra trước và mở PR

## Cài đặt: hai lệnh

**Khuyến nghị: cài bằng flint**

flint là trình quản lý skill ưu tiên cục bộ, mã nguồn mở: đăng ký skill này một lần và triển khai tới bất kỳ thư mục agent hay dự án nào. Nó chỉ đọc nguồn cục bộ và không clone thay bạn, nên nguồn cần đăng ký là thư mục bạn vừa clone ở trên. Miễn phí và mã nguồn mở; rất hoan nghênh một ngôi sao.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**Agent tự cài đặt dịch vụ**

Skill tự cài và khởi động dịch vụ khi cần, nên không phải clone trước. Môi trường chạy, cấu hình và video thành phẩm nằm trong cùng một gốc dữ liệu, và các lần sau không cài gì thêm.

**Hoặc: sao chép thủ công (không cần flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

Cùng một skill chỉ là thư mục thường: chép vào .agents/skills/ của dự án (agent nào đọc thư mục đó đều dùng được). Cái giá: lặp lại cho từng dự án và từng agent mới.

## Sau khi cài, hãy yêu cầu kết quả

- Tác vụ của tôi thất bại — tìm nguyên nhân và cho biết có đáng sửa không.
- Video sáng tạo ra không có tiếng. Tôi cần lời đọc và phụ đề — hãy thiết lập và chạy.
- Lấy tác vụ đã xong của tôi, cải thiện prompt phân cảnh rồi chỉ tạo lại phần bị ảnh hưởng.

- [Kho kỹ năng](https://github.com/lcy362/agnes-video-generator-skills)
- [Hướng dẫn đầy đủ (tài liệu trong kho)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## Nơi trợ lý giúp nhiều nhất: chế độ thủ công

Chế độ thủ công tạm dừng luồng tại một điểm kiểm tra: trợ lý đọc manifest sản phẩm, sửa tệp tại chỗ, hiển thị các bước sau sẽ chạy lại rồi xác nhận. "Trau chuốt lời đọc" trở thành một yêu cầu duy nhất.

- [Hướng dẫn chế độ thủ công](https://video.lichuanyang.top/vi/guides/manual-mode)

## Bắt đầu ngay

Không bắt buộc phải có trợ lý: Studio web không cần cài đặt, và bản tự lưu trữ đầy đủ tính năng nhất.

- [Hướng dẫn tự lưu trữ](https://video.lichuanyang.top/vi/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/vi/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/vi/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top