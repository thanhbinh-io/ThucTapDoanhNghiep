**Phạm Thanh Bình — BinhPT53**
# Tuần 2 — Prompt và đọc hiểu dự án

- **Dự án:** [Memos](https://github.com/usememos/memos)
- **Đối tượng học:** Module đăng nhập và xác thực.
- **Phạm vi:** Đăng nhập bằng mật khẩu, từ lúc gửi biểu mẫu đến khi giao diện xử lý phản hồi. Sơ đồ có thêm nhánh sai mật khẩu.
- **Công cụ:** Google Antigravity.

## Tài liệu nộp

| Phần | File | Nội dung |
| --- | --- | --- |
| Thực hành | [ThucHanh_Tuan2_BinhPT53.docx](ThucHanh_Tuan2_BinhPT53.docx) | So sánh ba prompt, ghi lại ba lượt đọc code và một lượt hỏi chéo. Có đối chiếu chỗ sai, sơ đồ nháp, sơ đồ sau khi sửa và mục lưu bộ mẫu. |
| Bắt buộc 1 | [BaiTap1_Tuan2_BinhPT53.docx](BaiTap1_Tuan2_BinhPT53.docx) | Năm prompt dùng lại có few-shot, ví dụ đầu vào, trích kết quả Antigravity đã ghi và nhận xét. |
| Bắt buộc 2 | [BaiTap2_Tuan2_BinhPT53.docx](BaiTap2_Tuan2_BinhPT53.docx) | Sơ đồ đăng nhập đã chỉnh, có số đánh dấu từng đoạn đã đối chiếu và danh sách file, dòng tương ứng. |
| Mở rộng | [MoRong_Tuan2_BinhPT53.docx](MoRong_Tuan2_BinhPT53.docx) | Prompt trước và sau khi cải tiến, giải thích từng thay đổi và trích hai kết quả cho cùng một lời gọi. |

## Minh chứng tiêu biểu

- Mở `web/src/components/PasswordSignInForm.tsx` ở dòng 52 để xem biểu mẫu gọi đăng nhập. Dòng 65–66 cho thấy giao diện đợi `initialize()` rồi chuyển trang.
- Mở `server/api/connect_services.go` ở dòng 88 và đối chiếu với câu trả lời khi hỏi chéo Antigravity. Cả hai đều chỉ đến lời gọi `s.APIService.SignIn`.
- Mở `server/api/auth_service.go` ở dòng 84–85 để xem nhánh sai mật khẩu dừng. Dòng 130–134 cho thấy `SignIn` tạo phản hồi sau khi nhận kết quả từ `doSignIn`. Đây là đoạn được chỉnh lại trong sơ đồ cuối.

Số dòng tham chiếu theo bản mã nguồn Memos dùng trong bài. Bài chỉ trích tên file, tên hàm và hành vi trong code.
