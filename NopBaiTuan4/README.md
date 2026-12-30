**Phạm Thanh Bình — BinhPT53**
# Tuần 4 — Kiểm soát và phân rã quy trình

- **Dự án:** [Memos](https://github.com/usememos/memos)
- **Đối tượng học:** Module đăng nhập và xác thực.
- **Phạm vi:** Chuẩn hóa 4 chú thích trong 3 file giao diện, kiểm tra thay đổi và lập lưu đồ đăng nhập bằng mật khẩu.
- **Công cụ:** Google Antigravity, Git, Babel, TypeScript, Vitest và Biome.
- **Bản mã nguồn đối chiếu:** `bff6d3033` (bản gốc) và `7347c8d98` (bản sau sửa trên nhánh `docs/auth-jsdoc-comments`).

## Tài liệu nộp

| Phần | File | Nội dung |
| --- | --- | --- |
| Thực hành | [ThucHanh_Tuan4_BinhPT53.docx](ThucHanh_Tuan4_BinhPT53.docx) | Năm bước thực hành, sai sót khi đo bản gốc và cách khắc phục. |
| Bắt buộc 1 | [BaiTap1_Tuan4_BinhPT53.docx](BaiTap1_Tuan4_BinhPT53.docx) | Bốn cặp dòng đã kiểm tra và kết quả đối chiếu hai phiên bản. |
| Bắt buộc 2 | [BaiTap2_Tuan4_BinhPT53.docx](BaiTap2_Tuan4_BinhPT53.docx) | Lưu đồ đăng nhập bằng mật khẩu và hai lựa chọn của người dùng ở B4 và B17. |
| Mở rộng | [MoRong_Tuan4_BinhPT53.docx](MoRong_Tuan4_BinhPT53.docx) | Kịch bản demo 5 phút và câu trả lời về lỗi lint. |

## File đi kèm

- [Diff của 3 file giao diện](01_Authentication_JSDoc.diff)
- [Báo cáo đối chứng](02_KetQuaDoiChung.md)
- [Log kiểm chứng](03_LogKiemChung.txt)

## Minh chứng tiêu biểu

- Git ghi nhận 4 dòng thêm và 4 dòng xóa. Babel xác nhận 967 token ngoài chú thích khớp về loại, giá trị và thứ tự.
- Hai phiên bản đều đạt 91/91 ca kiểm thử và build thành công. Lint mặc định vẫn báo lỗi trên cùng 766 file ở cả hai bản.
- Dòng 244 và 297 trong log ghi kết quả 6 ca kiểm thử của `password-sign-in-form.test.tsx`.

Tôi tái lập bản gốc từ commit cha sau khi sửa. Các ca kiểm thử giao diện dùng phản hồi giả lập. Chưa có minh chứng đăng nhập sai trực tiếp trên ứng dụng cho toàn bộ nhánh B10 → B16 → B17.
