---
name: tao-commit-message
description: >-
  Dùng khi người dùng yêu cầu viết mới hoặc chuẩn hóa commit message từ mô tả công việc sang tiếng Anh theo quy ước Conventional Commits rút gọn cá nhân trên dự án Memos. KHÔNG dùng khi người dùng yêu cầu đặt tên nhánh Git, viết code, giải thích code hoặc thực thi các lệnh Git (như git add, git commit, git push).
---

# Tạo Commit Message (Quy ước cá nhân — Dự án Memos)

Skill này chuyển mô tả công việc bằng tiếng Việt thành một commit message tiếng Anh ngắn gọn, thống nhất theo quy ước Conventional Commits rút gọn dùng cho việc học tập và phát triển cá nhân trên dự án Memos. Lưu ý: đây là quy ước cá nhân, không phải quy định bắt buộc chính thức của dự án Memos.

## Các bước

1. **Kiểm tra độ rõ ràng của thông tin đầu vào**:
   - Xác định từ mô tả của người dùng 2 yếu tố: **bản chất thay đổi** (thêm mới, sửa lỗi, tài liệu, kiểm thử, tái cấu trúc hay bảo trì) và **đối tượng/nội dung được thay đổi**.
   - Nếu mô tả quá chung chung hoặc thiếu thông tin (ví dụ chỉ nói "viết commit cho phần đăng nhập"), **dừng lại và hỏi rõ người dùng**, tuyệt đối không tự suy đoán hay tự bịa nội dung thay đổi.

2. **Chọn `<type>` phù hợp**:
   Phân loại công việc vào đúng 1 trong 6 nhãn sau:
   - `feat`: Thêm chức năng mới.
   - `fix`: Sửa lỗi.
   - `docs`: Cập nhật tài liệu.
   - `test`: Bổ sung hoặc chỉnh sửa kiểm thử.
   - `refactor`: Cải thiện cấu trúc code nhưng giữ nguyên hành vi bên ngoài.
   - `chore`: Công việc bảo trì, cập nhật cấu hình hoặc công cụ phụ trợ.
   *(Nếu mô tả có thể hiểu theo nhiều `<type>` khác nhau, hỏi lại người dùng để chốt đúng mục đích chính).*

3. **Viết phần `<description>` và ghép cấu trúc**:
   - Dịch ý chính của công việc sang tiếng Anh ngắn gọn, đi thẳng vào thay đổi cốt lõi.
   - Bắt đầu `<description>` bằng **động từ nguyên mẫu** ở thức mệnh lệnh (*imperative mood*: `add`, `correct`, `update`, `remove`, `extract`... — không dùng dạng `-ed`, `-ing` hay thêm `-s`).
   - Ghép theo đúng cấu trúc: `<type>: <description>` (có đúng một dấu hai chấm và một khoảng trắng sau `<type>`).

4. **Kiểm chứng quy tắc định dạng (Checklist)**:
   Kiểm tra commit message vừa ghép qua tất cả tiêu chí sau trước khi trả lời:
   - Đúng cấu trúc `<type>: <description>` với `<type>` thuộc `{feat, fix, docs, test, refactor, chore}`.
   - Ngôn ngữ tiếng Anh, mở đầu `<description>` là động từ nguyên mẫu.
   - Toàn bộ viết chữ thường, **ngoại trừ** các tên riêng hoặc từ viết tắt kỹ thuật cần giữ nguyên định dạng gốc (ví dụ: `README`, `JWT`, `SSO`, `OAuth2`, `API`, `Memos`).
   - **Không** có dấu chấm (`.`) ở cuối câu.
   - Tổng độ dài toàn bộ chuỗi `<type>: <description>` **không vượt quá 72 ký tự**. Nếu dài hơn 72 ký tự, rút gọn bớt từ thừa nhưng vẫn giữ nguyên ý chính.

5. **Trả kết quả**:
   - Khi đủ thông tin: chỉ trả về **đúng một dòng commit message** duy nhất — không kèm lời giải thích, không hiển thị số lượng ký tự và không bọc trong khối mã Markdown.
   - Khi thiếu thông tin: chỉ hỏi lại ngắn gọn đúng phần nội dung còn thiếu.

## Giới hạn

- Không coi quy ước Conventional Commits rút gọn cá nhân này là quy định chính thức của dự án Memos.
- Không kích hoạt hoặc lấn sân sang việc đặt tên nhánh Git, viết mã nguồn hay giải thích mã nguồn.
- Không tự bịa chi tiết thay đổi không có trong mô tả của người dùng; khi chưa rõ phải hỏi lại.
- Chỉ trả về **một** commit message duy nhất khi đã đủ thông tin, không liệt kê nhiều phương án gây nhiễu.
- Tuyệt đối không thực thi `git add`, `git commit`, `git push` hoặc bất kỳ thao tác nào làm thay đổi trạng thái repository.

## Ví dụ minh họa

### Ví dụ 1: Thêm chức năng mới (feat)
- Đầu vào: Viết commit message cho công việc: Thêm chức năng đăng nhập bằng email.
- Đầu ra:
feat: add email login

### Ví dụ 2: Sửa lỗi (fix)
- Đầu vào: Hãy viết commit message giúp mình: Sửa lỗi hiển thị thông báo đăng nhập.
- Đầu ra:
fix: correct login error message

### Ví dụ 3: Cập nhật tài liệu có tên file viết hoa (docs)
- Đầu vào: Chuẩn hóa thành commit message cho thay đổi: Cập nhật hướng dẫn cài đặt trong README.
- Đầu ra:
docs: update installation guide in README

### Ví dụ 4: Thiếu thông tin — Chỉ hỏi lại nội dung còn thiếu
- Đầu vào: Viết giúp mình commit message cho module xác thực.
- Đầu ra:
Bạn vui lòng cho biết loại thay đổi (thêm tính năng, sửa lỗi, tài liệu, kiểm thử, tái cấu trúc hay bảo trì) và chi tiết thay đổi cụ thể ở module xác thực là gì?
