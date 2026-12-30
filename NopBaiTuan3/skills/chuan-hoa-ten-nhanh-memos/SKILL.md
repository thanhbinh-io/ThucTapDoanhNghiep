---
name: chuan-hoa-ten-nhanh-memos
description: Dùng khi cần đề xuất tên nhánh Git mới theo quy ước cá nhân của dự án Memos. KHÔNG dùng để đổi tên nhánh hiện có, thực thi lệnh Git hoặc đặt tag phát hành.
---

# Chuẩn hóa tên nhánh Git cá nhân (Dự án Memos)

Skill này hỗ trợ đề xuất tên nhánh Git thống nhất theo **quy ước phát triển cá nhân** khi học tập và phát triển tính năng trên dự án Memos (Go và TypeScript), đặc biệt ở module đăng nhập và xác thực. Lưu ý: đây là quy ước cá nhân, không đại diện cho quy ước chính thức của dự án Memos.

## Các bước

1. **Thu thập và kiểm tra thông tin đầu vào**:
   - Xác định rõ 2 thông tin từ yêu cầu của người dùng: **loại thay đổi** (thêm mới, sửa lỗi, tài liệu hay kiểm thử) và **nội dung công việc cụ thể**.
   - Nếu thông tin còn mơ hồ hoặc thiếu một trong hai yếu tố trên, **dừng lại và hỏi rõ người dùng**, không tự suy đoán nội dung công việc.
   - Theo quy ước cá nhân này, không bắt buộc người dùng cung cấp mã ticket.

2. **Chọn `<loại>` nhánh phù hợp**:
   Ánh xạ công việc vào đúng 1 trong 4 loại sau:
   - `feature`: phát triển chức năng mới.
   - `fix`: sửa lỗi.
   - `docs`: cập nhật tài liệu.
   - `test`: bổ sung kiểm thử.
   *(Nếu công việc không thuộc rõ 1 trong 4 loại trên, hỏi lại người dùng để xác nhận loại nhánh mong muốn).*

3. **Tạo `<mô-tả-ngắn>` và ghép tên nhánh**:
   - Dịch hoặc tóm tắt nội dung công việc sang tiếng Anh ngắn gọn (khoảng 2–4 từ khóa cốt lõi phản ánh đúng chức năng hoặc vấn đề).
   - Ghép theo cấu trúc: `<loại>/<mô-tả-ngắn>`.

4. **Kiểm chứng định dạng tên nhánh**:
   Đảm bảo tên nhánh thỏa mãn đồng thời tất cả điều kiện sau trước khi trả kết quả:
   - Có đúng một dấu `/` ngăn cách `<loại>` và `<mô-tả-ngắn>`.
   - `<loại>` nằm trong tập hợp `{feature, fix, docs, test}`.
   - Toàn bộ chuỗi dùng tiếng Anh không dấu, chỉ gồm chữ cái thường (`a-z`), chữ số (`0-9`) khi thật sự cần thiết (như `oauth2`), và dấu gạch ngang (`-`) phân cách các từ trong phần mô tả.
   - Không chứa chữ in hoa, khoảng trắng, dấu gạch dưới (`_`), ký tự đặc biệt hoặc dấu `-` ở đầu/cuối.
   - Không trùng với nhánh chính `main` hoặc nhánh làm việc gốc `feature/personal-memos`.

5. **Trả kết quả**:
   - Trả về **duy nhất 1 tên nhánh** hợp lệ.
   - Giải thích ngắn gọn lý do chọn `<loại>` và ý nghĩa phần `<mô-tả-ngắn>`.

## Giới hạn

- Không khẳng định quy ước cá nhân này là quy ước chính thức của dự án Memos; không tự kết luận Memos có hay không có quy định bắt buộc mã ticket khi chưa đủ bằng chứng.
- Không tự suy đoán mục đích công việc khi người dùng mô tả chưa rõ; không tự ý bịa mã ticket.
- Chỉ trả về **một** tên nhánh hợp lệ duy nhất, không liệt kê nhiều lựa chọn thay thế.
- Tuyệt đối không thực thi bất kỳ thao tác thay đổi trạng thái Git nào: không tự tạo nhánh, không đổi tên nhánh hiện có (local hay remote), không xóa nhánh, không chuyển nhánh (`checkout`/`switch`), không `commit` và không `push`.

## Ví dụ minh họa (Module Đăng nhập & Xác thực của Memos)

### Ví dụ 1: Đủ thông tin — Phát triển chức năng mới
- **Đầu vào**: "Đặt tên nhánh giúp mình cho việc thêm chức năng đăng nhập bằng email trong Memos."
- **Đầu ra**:
  - Tên nhánh đề xuất: `feature/email-login`
  - Lý do: Đây là chức năng mới nên dùng loại `feature`; phần mô tả `email-login` tóm tắt ngắn gọn bằng tiếng Anh chữ thường, nối bằng dấu gạch ngang đúng nội dung đăng nhập bằng email.

### Ví dụ 2: Đủ thông tin — Sửa lỗi xác thực
- **Đầu vào**: "Mình cần sửa lại thông báo lỗi đăng nhập trên trang SignIn khi nhập sai mật khẩu."
- **Đầu ra**:
  - Tên nhánh đề xuất: `fix/login-error-message`
  - Lý do: Công việc khắc phục lỗi hiển thị thông báo khi đăng nhập nên dùng `fix`; `login-error-message` mô tả rõ đối tượng được sửa theo đúng chuẩn chữ thường và gạch ngang.

### Ví dụ 3: Đủ thông tin — Tài liệu & Kiểm thử
- **Đầu vào**: "Mình muốn viết tài liệu mô tả luồng xác thực JWT và session của Memos."
  - **Đầu ra**: `docs/authentication-flow` — Lý do: Cập nhật tài liệu kỹ thuật nên chọn `docs`, kết hợp mô tả ngắn `authentication-flow`.
- **Đầu vào**: "Mình sắp viết thêm unit test cho chức năng đăng nhập người dùng."
  - **Đầu ra**: `test/user-login` — Lý do: Bổ sung kiểm thử nên chọn `test`, kết hợp phạm vi kiểm thử `user-login`.

### Ví dụ 4: Thiếu thông tin — Phải hỏi lại người dùng
- **Đầu vào**: "Đặt cho mình một tên nhánh liên quan đến phần đăng nhập của Memos."
- **Đầu ra**:
  - "Để đề xuất đúng 1 tên nhánh theo quy ước cá nhân, bạn cho mình biết thêm nhé:
    1. Bạn dự định làm loại công việc nào (`feature` - thêm tính năng, `fix` - sửa lỗi, `docs` - viết tài liệu, hay `test` - thêm kiểm thử)?
    2. Nội dung cụ thể bạn muốn xử lý ở phần đăng nhập là gì (ví dụ: đăng nhập bằng email, sửa lỗi thông báo, hay kiểm thử token)?"
