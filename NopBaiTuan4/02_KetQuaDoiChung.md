# BÁO CÁO KẾT QUẢ ĐỐI CHỨNG KIỂM CHỨNG – BÀI TẬP 1 (TUẦN 4)
## Chuẩn hóa chú thích JSDoc cho các Component giao diện Đăng nhập & Xác thực (Dự án Memos)

---

## 1. Mục tiêu thay đổi

Thực hiện một thay đổi hàng loạt nhỏ, an toàn, có kiểm soát và có thể kiểm chứng khách quan trên hệ thống giao diện Đăng nhập & Xác thực (Frontend Authentication) của dự án **Memos**:
- Chuyển đổi các chú thích mô tả dòng đơn thông thường (`// Nội dung chú thích`) nằm ngay phía trên các React component giao diện xác thực sang định dạng chú thích tài liệu JSDoc một dòng (`/** Nội dung chú thích */`), đồng bộ với phong cách JSDoc đã có sẵn trên các component cùng nhóm (như `AuthFooter` và `AuthPageLayout`).
- Bảo toàn nguyên văn 100% nội dung câu chữ bên trong chú thích.
- Không thay đổi bất kỳ mã nguồn thực thi, kiểu dữ liệu TypeScript, cấu trúc JSX, props, API, import hay cấu hình công cụ nào.

---

## 2. Phạm vi 3 file và 4 vị trí

Phạm vi thay đổi được khoanh vùng cứng ở **3 file mã nguồn viết tay** và đúng **4 vị trí chú thích**:

| STT | Đường dẫn file | Tên Component | Dòng thực tế | Trước khi sửa (`bff6d3033`) | Sau khi sửa (`7347c8d98`) |
| :---: | :--- | :--- | :---: | :--- | :--- |
| 1 | `web/src/components/AuthNotice.tsx` | `AuthNotice` | Dòng `4` | `// A line inside the card that the visitor should read before acting: why a form failed, or why they landed here.` | `/** A line inside the card that the visitor should read before acting: why a form failed, or why they landed here. */` |
| 2 | `web/src/components/AuthPageLayout.tsx` | `AuthLinkPrompt` | Dòng `16` | `// "Don't have an account yet? Sign up" style prompt for hopping between auth pages.` | `/** "Don't have an account yet? Sign up" style prompt for hopping between auth pages. */` |
| 3 | `web/src/components/AuthPageLayout.tsx` | `AuthBackLink` | Dòng `26` | `// The way back from a page reached off the sign-in path, such as administrator sign-in or a failed SSO return.` | `/** The way back from a page reached off the sign-in path, such as administrator sign-in or a failed SSO return. */` |
| 4 | `web/src/components/CredentialFields.tsx` | `CredentialFields` | Dòng `18` | `// Username + password field pair shared by the sign-in and sign-up forms.` | `/** Username + password field pair shared by the sign-in and sign-up forms. */` |

- Tổng số file thay đổi: **3 file** (`AuthNotice.tsx`: 22 dòng; `AuthPageLayout.tsx`: 61 dòng; `CredentialFields.tsx`: 84 dòng — tổng cộng **167 dòng vật lý / 155 dòng không rỗng** trước và sau khi sửa).
- Tổng số dòng thêm/xóa theo Git: **`4 insertions(+), 4 deletions(-)`**.

---

## 3. Phân mức an toàn

| Hệ thống phân loại | Mức an toàn | Giải thích căn cứ |
| :--- | :--- | :--- |
| **Lý thuyết Tuần 4** *(Mức 1: định dạng, Mức 2: diễn đạt lại, Mức 3: logic)* | **Mức 1 – Định dạng** | Thay đổi chỉ chuyển cặp ký hiệu bao chú thích từ `// ...` sang `/** ... */`, giữ nguyên 100% câu chữ (không viết lại hay diễn đạt lại như Mức 2) và không can thiệp vào bất kỳ biểu thức hay câu lệnh thực thi nào (không phải Mức 3). |
| **Case study K09** *(Mức 1: định dạng, Mức 2: chú thích, Mức 3: viết lại tương đương, Mức 4: chỉ báo cáo)* | **Mức 2 – Chú thích** | Trong khung phân loại K09, Mức 1 dành cho khoảng trắng/xuống dòng thuần túy; việc thay đổi loại token chú thích từ `CommentLine` sang JSDoc `CommentBlock` (gắn vào metadata tài liệu của symbol trong trình phân tích cú pháp) thuộc Mức 2 – Chú thích. |

Các điều kiện an toàn đã xác minh trên cả 4 vị trí:
- Cả 3 file đều không phải file sinh tự động (không thuộc `proto/gen/` hay `web/src/types/proto/`).
- Không chứa chỉ thị điều khiển công cụ (`@ts-*`, `biome-ignore`, `eslint-*`, `@__PURE__`, `vite-ignore`).
- Không chứa thẻ JSDoc kiểu dữ liệu (`@param`, `@returns`, `@type`, `@deprecated`) hay ký tự đóng `*/`.
- Độ dài dòng dài nhất sau khi thêm 4 ký tự là `117` ký tự (`AuthNotice.tsx` dòng 4), nằm dưới ngưỡng `lineWidth: 140` của `web/biome.json`.

---

## 4. Thông tin Commit gốc và Commit sau sửa

| Thuộc tính | Phiên bản gốc (Commit cha) | Phiên bản sau thay đổi (Commit con) |
| :--- | :--- | :--- |
| **Mã commit ngắn** | `bff6d3033` | `7347c8d98` |
| **Mã commit đầy đủ (SHA-1)** | `bff6d303394d8fd2578a17cb0489879b45fb7f15` | `7347c8d98f921bd784883b13ab88055f8ffd838d` |
| **Quan hệ phả hệ Git** | Cha trực tiếp của `7347c8d98` (`7347c8d98^`) | Con trực tiếp của `bff6d3033` |
| **Thông điệp commit** | `fix(attachment): store a re-encoded image under the media type it is encoded as (#6747)` | `docs: standardize JSDoc comments in auth UI components` |
| **Nhánh tham chiếu** | `detached HEAD` (trên worktree đối chứng) / `feature/personal-memos` (trên repo gốc) | `docs/auth-jsdoc-comments` (trên worktree thực hành) |

> **Ghi nhận trung thực về trình tự thời gian kiểm chứng:**
> - **Không chạy baseline trước lần sửa ban đầu:** Ở giai đoạn trước khi chỉnh sửa 4 dòng chú thích và tạo commit `7347c8d98`, các lệnh `tsc`, `biome`, `vitest` và `vite build` chưa được chạy để lấy số liệu nền.
> - **Số liệu bản gốc được tái lập hồi cứu:** Toàn bộ số liệu kiểm tra của commit `bff6d3033` trong báo cáo này được **tái lập từ commit cha (`7347c8d98^`) trên một worktree cô lập độc lập sau khi thay đổi đã được commit**, sử dụng cùng câu lệnh, cùng tham số và cùng phiên bản bộ công cụ với bản sau sửa `7347c8d98`.

---

## 5. Phương pháp cô lập bằng Git Worktree

Để bảo vệ tuyệt đối trạng thái đang làm việc dở của thư mục gốc (vốn có sẵn thay đổi `M README.md` và 3 mục untracked) đồng thời cho phép đo đạc đối chứng khách quan giữa hai commit mà không phải `checkout` hay `reset` qua lại, hệ thống được tách thành **3 worktree riêng biệt**:

1. **Repository gốc** (`<WORKSPACE_ROOT>/memos`):
   - Đứng yên tại nhánh `feature/personal-memos` (`bff6d3033`), giữ nguyên hiện trạng ban đầu, không bị can thiệp trong suốt quá trình thực thi và đối chứng.
2. **Worktree thực hành** (`<WORKSPACE_ROOT>/memos-auth-jsdoc`):
   - Tạo từ `bff6d3033` trên nhánh mới `docs/auth-jsdoc-comments`; dùng để thực hiện 4 dòng thay đổi JSDoc và lưu commit `7347c8d98`.
   - Sử dụng Directory Junction tại `web/node_modules` trỏ sang `web/node_modules` của repository gốc (kèm cờ `--config.verify-deps-before-run=false` khi gọi `pnpm` để ngăn `pnpm@11` can thiệp vào thư mục phụ thuộc gốc).
3. **Worktree đối chứng tái lập** (`<WORKSPACE_ROOT>/memos-baseline-bff6d3033`):
   - Tạo bằng `git worktree add --detach` trực tiếp tại commit cha `bff6d3033`.
   - Khởi tạo thư mục **`web/node_modules` vật lý độc lập** từ bộ đệm gói cục bộ bằng lệnh `pnpm install --frozen-lockfile --offline` (không tải mạng, không sửa `pnpm-lock.yaml`, không chạm vào `node_modules` của repository gốc).

---

## 6. Điều kiện môi trường kiểm tra

| Thông số môi trường | Bản gốc tái lập (`bff6d3033`) | Bản sau sửa (`7347c8d98`) | Đánh giá tương đương |
| :--- | :--- | :--- | :--- |
| **Hệ điều hành** | Windows (`win32-x64`) | Windows (`win32-x64`) | Giống hệt |
| **Node.js** | `v24.21.0` | `v24.21.0` | Giống hệt |
| **pnpm CLI thực thi** | `11.29.1` (`packageManager: pnpm@11.0.1`) | `11.29.1` (`packageManager: pnpm@11.0.1`) | Giống hệt |
| **SHA-256 `web/pnpm-lock.yaml`** | `13FA12A902BA945C583406D5E86DD0EAA6C50D79BDC88747000DCB74881E5178` | `13FA12A902BA945C583406D5E86DD0EAA6C50D79BDC88747000DCB74881E5178` | Trùng khớp 100% |
| **Bố trí `web/node_modules`** | Thư mục cài đặt độc lập (`--frozen-lockfile --offline`) | Directory Junction trỏ sang `web/node_modules` của repo gốc | **Khác cách bố trí vật lý**, cùng phiên bản gói theo lockfile |
| **TypeScript (`tsc -v`)** | `Version 7.0.2` | `Version 7.0.2` | Giống hệt |
| **Biome (`biome --version`)** | `Version: 2.6.9` | `Version: 2.6.9` | Giống hệt |
| **Vitest (`vitest --version`)** | `vitest/5.1.2 win32-x64 node-v24.21.0` | `vitest/5.1.2 win32-x64 node-v24.21.0` | Giống hệt |
| **Vite (`vite --version`)** | `vite/8.3.8 win32-x64 node-v24.21.0` | `vite/8.3.8 win32-x64 node-v24.21.0` | Giống hệt |
| **Các gói liên quan chính** | `react@19.3.1`, `@babel/core@7.29.0`, `babel-plugin-react-compiler@1.0.0`, `@testing-library/react@16.3.3`, `jsdom@31.0.1`, `@usememos/ui@26.12.2` | `react@19.3.1`, `@babel/core@7.29.0`, `babel-plugin-react-compiler@1.0.0`, `@testing-library/react@16.3.3`, `jsdom@31.0.1`, `@usememos/ui@26.12.2` | Giống hệt |
| **Cấu hình xuống dòng (EOL)** | Git `core.autocrlf=true`, `web/biome.json` `lineEnding: "lf"`.<br>• 3 file mục tiêu: `i/lf w/crlf`<br>• `useSearchMatchHighlight.ts`: `i/-text w/-text` (`101` dòng `LF` trên đĩa do chứa byte NUL `\0`) | Git `core.autocrlf=true`, `web/biome.json` `lineEnding: "lf"`.<br>• 3 file mục tiêu: `i/lf w/crlf`<br>• `useSearchMatchHighlight.ts`: `i/-text w/-text` (`101` dòng `LF` trên đĩa do chứa byte NUL `\0`) | Giống hệt |
| **Trạng thái Git trước khi đo** | Clean (`git status --short` rỗng) | Clean (`git status --short` rỗng) | Giống hệt |

---

## 7. Bảng so sánh số liệu hai phiên bản

| Hạng mục đo đạc | Bản gốc tái lập (`bff6d3033`) | Bản sau sửa (`7347c8d98`) | Chênh lệch | Exit code (Gốc / Sau sửa) | Nhận xét |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Số file thay đổi** | — | 3 file (`+4 / -4` dòng) | 3 file trong phạm vi | `0` | Đúng 4 dòng chú thích mục tiêu |
| **Tổng số dòng vật lý (3 file)** | `167` dòng (`22 + 61 + 84`) | `167` dòng (`22 + 61 + 84`) | `0` dòng | — | Không thêm/bớt dòng |
| **Tổng số token thực thi (ngoài comment)** | `967` tokens (`378 + 134 + 455`) | `967` tokens (`378 + 134 + 455`) | `0` token khác biệt | `0` / `0` | Trùng khớp 100% từng loại và chuỗi token thực thi |
| **TypeScript Typecheck (`tsc --noEmit --skipLibCheck`)** | **PASS** (`0` lỗi, `5435 ms`) | **PASS** (`0` lỗi, `7859 ms`) | `0` lỗi | `0` / `0` | Không phát sinh lỗi kiểu |
| **Biome trên 7 file liên quan (`--line-ending=crlf`)** | **PASS** (`Checked 7 files in 39ms`) | **PASS** (`Checked 7 files in 26ms`) | `0` lỗi | `0` / `0` | 3 file sửa + 4 file test auth đạt chuẩn Biome |
| **Lint mặc định toàn frontend (`pnpm lint`)** | **FAIL** (`Checked 770 files`, **`766` errors**, `0` warnings) | **FAIL** (`Checked 770 files`, **`766` errors**, `0` warnings) | `0` lỗi mới, `0` lỗi mất đi | `1` / `1` | Cả 766 lỗi đều là lỗi format EOL (`CRLF` vs `LF`) có sẵn trên Windows |
| **Biome toàn frontend với `--line-ending=crlf`** | **FAIL** (`Checked 770 files`, **`1` error**, `0` warnings) | **FAIL** (`Checked 770 files`, **`1` error**, `0` warnings) | `0` lỗi mới, `0` lỗi mất đi | `1` / `1` | Cùng 1 lỗi ngoài phạm vi (`useSearchMatchHighlight.ts`) |
| **Vitest Authentication (số file test)** | **11 / 11** passed (`0` fail, `0` skip) | **11 / 11** passed (`0` fail, `0` skip) | `0` | `0` / `0` | Tất cả suite xác thực đều xanh |
| **Vitest Authentication (số test case)** | **91 / 91** passed (`27.11s`) | **91 / 91** passed (`24.92s`) | `0` | `0` / `0` | Không thay đổi kết quả kiểm thử |
| **Production Build (`pnpm build` / `vite build`)** | **PASS** (`4402` modules, `144` files precached / `3.94 MiB`, `25.40s`) | **PASS** (`4402` modules, `144` files precached / `3.94 MiB`, `29.27s`) | `0` module lệch | `0` / `0` | Biên dịch thành công, cùng các cảnh báo có sẵn |

---

## 8. Kết quả đối chiếu Token mã nguồn

Sử dụng bộ phân tích cú pháp `@babel/core` (`plugins: ["typescript", "jsx"]`, `tokens: true`) tách riêng các token chú thích (`CommentLine`, `CommentBlock`) khỏi luồng lexical token thực thi trên cả hai worktree:

| File | Token thực thi (`bff6d3033`) | Token thực thi (`7347c8d98`) | Khớp tuyệt đối từng phần tử | Biến đổi ở tầng token chú thích |
| :--- | :---: | :---: | :---: | :--- |
| `web/src/components/AuthPageLayout.tsx` | `378` | `378` | `true` (100%) | 2 token tại dòng 16 và dòng 26: `CommentLine` → `CommentBlock` |
| `web/src/components/AuthNotice.tsx` | `134` | `134` | `true` (100%) | 1 token tại dòng 4: `CommentLine` → `CommentBlock` |
| `web/src/components/CredentialFields.tsx` | `455` | `455` | `true` (100%) | 1 token tại dòng 18: `CommentLine` → `CommentBlock` |
| **Tổng cộng** | **`967`** | **`967`** | **`true` (100%)** | **Đúng 4 token chú thích** |

*(Lưu ý kỹ thuật đã ghi nhận: dự án sử dụng `typescript@7.0.2` — bản biên dịch Go native không còn cung cấp JS Scanner API `ts.ScriptTarget.Latest` qua `require("typescript")`, nên `@babel/core@7.29.0` có sẵn trong `devDependencies` của dự án được dùng làm parser chuẩn cho cú pháp TypeScript + JSX).*

---

## 9. Kết quả TypeScript, Vitest, Biome và Build

1. **TypeScript (`tsc --noEmit --skipLibCheck`):**
   - Cả bản gốc tái lập và bản sau sửa đều trả về `exit code 0` với đầu ra rỗng (0 lỗi kiểu trên toàn bộ `src` và `tests`).
2. **Biome trên 7 file liên quan (`--line-ending=crlf`):**
   - Kiểm tra 3 file đã sửa (`AuthPageLayout.tsx`, `AuthNotice.tsx`, `CredentialFields.tsx`) và 4 file test giao diện xác thực (`auth-page-layout.test.tsx`, `password-sign-in-form.test.tsx`, `sign-in-page.test.tsx`, `sso-auth-pages.test.tsx`): cả hai phiên bản đều **PASS (`exit code 0`, `No fixes applied`)**.
3. **Vitest trên 11 bộ kiểm thử Authentication:**
   - Gồm: `oauth.test.ts` (2), `redirect-safety.test.ts` (14), `sso.test.ts` (3), `auth-redirect.test.ts` (7), `auth-context-initialization.test.tsx` (15), `sign-in-page.test.tsx` (2), `auth-page-layout.test.tsx` (5), `sso-callback.test.tsx` (5), `password-sign-in-form.test.tsx` (6), `sso-auth-pages.test.tsx` (18), `router-config.test.tsx` (14).
   - Cả hai phiên bản đều đạt **11/11 test files passed, 91/91 tests passed, 0 failed, 0 skipped (`exit code 0`)**.
4. **Frontend Production Build (`pnpm build`):**
   - Cả hai phiên bản đều biên dịch thành công `4402 modules transformed`, precache Service Worker `144 files (3.94 MiB)` với cùng định danh bản in `service worker e9e827e8c29f` và cùng các tên file hash hiển thị trên log (`AuthContext-Bwoq2XzK.js`, `index-BbPxE96i.js`, ...), `exit code 0`.
   - Cả hai phiên bản cùng xuất hiện 2 cảnh báo có sẵn của Vite/Rolldown: cảnh báo chunk > 500 kB và `[INEFFECTIVE_DYNAMIC_IMPORT]` ở `src/pages/NotFound.tsx`.
   - **Lưu ý giới hạn:** Mặc dù số lượng module, kích thước hiển thị, tên chunk hash và mã hash precache Service Worker trên log hoàn toàn trùng khớp, chúng tôi **chưa thực hiện phép băm đối chiếu từng byte (byte-for-byte binary diff) trên toàn bộ tất cả các file trong hai thư mục `web/dist`**, nên không khẳng định tuyệt đối mọi byte của mọi file đầu ra đều giống hệt nhau.

---

## 10. Phân tích đầy đủ các lỗi Lint đã phát hiện

Để vượt qua giới hạn hiển thị 20 lỗi mặc định của CLI (`Diagnostics not shown: 746`), phép kiểm tra đã xuất báo cáo JSON đầy đủ bằng `--reporter=json --max-diagnostics=2000` (`diagnosticsNotPrinted: 0`) trên cả hai worktree và đối chiếu toàn bộ 770 file:

1. **Khi chạy `pnpm lint` mặc định (`biome check src tests` với cấu hình `"lineEnding": "lf"` trong `web/biome.json`):**
   - **Kết quả:** **FAIL (`exit code 1`)** với đúng **766 lỗi (`category: "format", severity: "error"`) và 0 cảnh báo** trên cả `bff6d3033` lẫn `7347c8d98`.
   - **Nguyên nhân gốc:** Git trên máy Windows đang cấu hình `core.autocrlf=true`, tự động chuyển ký tự xuống dòng của 766 file văn bản thành `CRLF` trên đĩa khi checkout, trái với `"lineEnding": "lf"` trong `web/biome.json`.
   - **Đối chiếu từng phần tử giữa hai commit:** Danh sách 766 file báo lỗi ở `bff6d3033` và `7347c8d98` **trùng khớp 100% theo đúng thứ tự (`exactKeyOrderMatch: true`, 766 lỗi chung, 0 lỗi mới phát sinh, 0 lỗi mất đi)**. Cả 3 file sửa JSDoc đều nằm trong 766 file bị báo lỗi format EOL này ở cả hai bản, và không có bất kỳ lỗi quy tắc `lint/*` nào.

2. **Khi chạy `biome check --line-ending=crlf src tests` trên toàn bộ frontend:**
   - **Kết quả:** **FAIL (`exit code 1`)** với đúng **1 lỗi (`category: "format", severity: "error"`) và 0 cảnh báo** trên cả `bff6d3033` lẫn `7347c8d98`.
   - **File duy nhất bị lỗi:** `src/components/MemoEditor/view/useSearchMatchHighlight.ts` (ngoài phạm vi Authentication).
   - **Nguyên nhân gốc:** File này chứa 2 byte NUL (`0x00`) trong chuỗi literal `terms.join("\0")` / `termsKey.split("\0")` (dòng 61 và 67), khiến Git nhận diện là dữ liệu nhị phân (`i/-text w/-text`) và không chuyển sang `CRLF` khi checkout (trên đĩa giữ nguyên `101` dòng `LF`, `0` dòng `CRLF`). Khi ép cờ `--line-ending=crlf`, toàn bộ 766 file `CRLF` (bao gồm 3 file sửa JSDoc) chuyển sang **PASS (0 lỗi)**, còn riêng file `LF` này bị báo lỗi ngược lại.
   - **Giao của tập lỗi mặc định (766 file) và tập lỗi CRLF (1 file) là rỗng (`0` file):** Chứng minh trên toàn bộ 770 file được Biome quét, không có bất kỳ lỗi cú pháp, lỗi quy tắc lint hay lỗi định dạng phi-EOL nào.

---

## 11. Kết luận và Hạn chế

### Kết luận dựa trên bằng chứng
- Commit `7347c8d98` đáp ứng chính xác mục tiêu chuẩn hóa 4 dòng chú thích JSDoc trên 3 component giao diện xác thực (`+4 / -4` dòng), không thay đổi bất kỳ token mã thực thi nào (`967/967` tokens khớp 100%).
- Qua đối chứng thực nghiệm với bản gốc tái lập `bff6d3033`, thay đổi **không tạo ra bất kỳ lỗi mới hay sự thoái lui nào** trên TypeScript typecheck, Biome lint, 91 ca kiểm thử Vitest Authentication và quá trình build production của Vite.

### Các hạn chế và giới hạn của phép kiểm chứng (ghi nhận bắt buộc)
1. **Không có baseline trước khi sửa lần đầu:** Phép đo trên `bff6d3033` là phép tái lập hồi cứu từ commit cha sau khi commit `7347c8d98` đã hoàn tất.
2. **Trạng thái Lint toàn dự án trên máy Windows:** Lệnh `pnpm lint` mặc định vẫn FAIL với 766 lỗi EOL trên cả hai bản, và `biome check --line-ending=crlf src tests` vẫn FAIL với 1 lỗi ngoài phạm vi (`useSearchMatchHighlight.ts`) trên cả hai bản; chỉ phép kiểm tra `biome check --line-ending=crlf` khoanh vùng trên 7 file liên quan đạt PASS hoàn toàn.
3. **Khác biệt cách bố trí `node_modules`:** Worktree đối chứng `bff6d3033` sử dụng thư mục `node_modules` cài độc lập từ local store (`--frozen-lockfile --offline`), trong khi worktree thực hành `7347c8d98` sử dụng Directory Junction trỏ về `node_modules` của repository gốc (dù cùng một file `pnpm-lock.yaml` và cùng phiên bản mọi công cụ).
4. **Chưa kiểm chứng trên môi trường Linux CI:** Toàn bộ kiểm chứng được thực hiện cục bộ trên Windows (`win32-x64`), chưa chạy trên môi trường `ubuntu-latest` gốc chuẩn `LF` của GitHub Actions.
5. **Giới hạn phạm vi bảo toàn hành vi và sản phẩm build:** Kết quả chỉ chứng minh tính tương đương trong phạm vi phân tích lexical token, kiểm tra kiểu tĩnh, 11 bộ unit test Authentication (91 tests) và quá trình đóng gói Vite; **không khẳng định mọi hành vi runtime ngoài phạm vi kiểm thử đều được bảo toàn tuyệt đối**, và **không khẳng định mọi byte của toàn bộ thư mục sản phẩm build `web/dist` đều giống hệt nhau** khi chưa chạy so sánh nhị phân toàn phần.

---

## 12. Bài học rút ra về kiểm soát AI trong Kỹ thuật Phần mềm

1. **Tách bạch cứng giai đoạn CHỈ ĐỌC (Read-Only) và giai đoạn GHI (Write):** Việc bắt buộc AI khảo sát, xác minh số dòng thực tế, kiểm tra 6 tiêu chí an toàn và trình bày **DIFF DỰ KIẾN** để con người duyệt trước khi sửa giúp triệt tiêu rủi ro AI tự ý "dọn dẹp" lan man ngoài phạm vi.
2. **Luôn đo Baseline TRƯỚC khi sửa mã nguồn:** Việc bỏ qua bước chạy baseline trước khi sửa dẫn tới phải tốn thêm một chu trình dựng worktree đối chứng hồi cứu và làm giảm tính chặt chẽ về trình tự thời gian của bằng chứng. Trong quy trình chuẩn, bước thu thập baseline phải nằm ngay trước thao tác ghi file đầu tiên.
3. **Không che giấu hoặc làm tròn kết quả công cụ thất bại:** Khi `pnpm lint` mặc định báo 766 lỗi trên Windows, nếu chỉ chạy lint trên 7 file rồi báo cáo "Lint PASS" mà không giải trình 766 lỗi CRLF và 1 lỗi file chứa byte NUL sẽ tạo ra báo cáo thiếu trung thực. Phân tích tận gốc bằng dữ liệu JSON (`--max-diagnostics=2000`) và đối chứng với commit cha mới là cách chứng minh khoa học.
4. **Cô lập bằng `git worktree` và phụ thuộc độc lập:** Sử dụng `git worktree` giúp giữ sạch tuyệt đối nhánh làm việc gốc đang có thay đổi dở dang; đồng thời cần lưu ý Directory Junction không phải là cơ chế chỉ đọc (công cụ như `pnpm` có thể cố xóa/cập nhật qua junction nếu không khóa cờ hoặc tách `node_modules` độc lập).
5. **Kiểm chứng bằng Parser thay vì chỉ nhìn mắt thường:** Với các thay đổi hàng loạt ở mức định dạng/chú thích, một script nhỏ dùng parser chính thức (`@babel/core` / compiler AST) để đối chiếu chuỗi token thực thi trước và sau sửa mang lại độ tin cậy toán học cao hơn nhiều so với chỉ đọc diff thủ công.
