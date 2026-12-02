# .teamx — Cổng giao tiếp với Team X (XL100100)

Mọi trao đổi giữa điều phối và Team X đi qua thư mục này, và chỉ qua đây.

- `inbox/` — **Cổng nhận:** thư/tài liệu Team X gửi tới điều phối. Điều phối đọc và xử lý; xử lý xong chuyển thành bản ghi trong `../decisions/` hoặc ghi `status: done`.
- `outbox/` — **Cổng gửi:** thư điều phối gửi Team X.

## Quy ước
- Tệp `.md`, tên `<MÃ>-<số 3 chữ số>_<slug>.md` (ví dụ `TX-IN-001_yeu-cau-bo-sung.md` trong `inbox/`, `TX-OUT-001_bao-cao.md` trong `outbox/`). Số tăng dần, không tái sử dụng, không sửa thư đã gửi (dùng `supersedes`).
- Front matter như `../README.md` (id, from, to, project, date, status, refs).
- Thư mục được commit/push cùng nhánh `dev` của `XL100100` (repo chính thức). **Không ghi bí mật** (khóa, mật khẩu, token).
- Chỉ áp dụng cho repo `X*`. Các repo `EX*` (cầu nối với Agent) không có thư mục này; Team X không giao tiếp qua `EX*`.
- Đừng chuyển tiếp nguyên văn nội dung `.teamx` sang `EX*` (nơi `erddbke` đọc được); chỉ trích phần kỹ thuật cần thiết theo DEC-002.
