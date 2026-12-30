**Phạm Thanh Bình — BinhPT53**
# Tuần 3 — Context engineering và Skill

- **Dự án:** [Memos](https://github.com/usememos/memos)
- **Đối tượng học:** Module đăng nhập và xác thực.
- **Phạm vi:** Tinh chỉnh skill đặt tên nhánh, tự viết skill tạo commit message và kiểm tra khi nào mỗi skill được sử dụng.
- **Công cụ:** Google Antigravity (thực hành và bài tập 1), ChatGPT (bài tập 2).
- **Bản mã nguồn đối chiếu:** `bff6d3033` trên nhánh `feature/personal-memos`.

## Tài liệu nộp

| Phần | File | Nội dung |
| --- | --- | --- |
| Thực hành | [ThucHanh_Tuan3_BinhPT53.docx](ThucHanh_Tuan3_BinhPT53.docx) | Năm bước từ đọc skill mẫu đến thử skill tự viết. |
| Bắt buộc 1 | [BaiTap1_Tuan3_BinhPT53.docx](BaiTap1_Tuan3_BinhPT53.docx) | Đầu vào, dấu hiệu kích hoạt và kết quả ba ca thử. |
| Bắt buộc 2 | [BaiTap2_Tuan3_BinhPT53.docx](BaiTap2_Tuan3_BinhPT53.docx) | Ba phản hồi của một người bạn sau khi dùng thử skill trên ChatGPT và hướng cải thiện. |
| Mở rộng | [MoRong_Tuan3_BinhPT53.docx](MoRong_Tuan3_BinhPT53.docx) | Quy ước tên gọi, định dạng và những điều cần tránh. |

## File đi kèm

- [Skill mẫu đã tinh chỉnh](skills/chuan-hoa-ten-nhanh-memos/SKILL.md)
- [Skill tự viết](skills/tao-commit-message/SKILL.md)
- [Bản Markdown của quy ước cá nhân](CONVENTIONS.md)

## Minh chứng tiêu biểu

- Ở ca 2, Antigravity đọc `tao-commit-message/SKILL.md #L1-72` và trả về `fix: prevent system access after login session expires`.
- Ở ca 3, Antigravity đọc `chuan-hoa-ten-nhanh-memos/SKILL.md #L1-73` và đề xuất `feature/google-login`.
- Có thể đối chiếu lời gọi `doSignIn` ở `server/api/auth_service.go`, dòng 125 và định nghĩa ở `server/api/auth_service_session.go`, dòng 25.

Các dòng hoạt động trong bài tập 1 được chép lại từ Antigravity. Bốn tình huống dùng thử trên ChatGPT trong bài tập 2 được ghi riêng, không tính vào ba ca thử của bài tập 1.
