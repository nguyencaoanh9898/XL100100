# .teamx — Cổng giao tiếp với Team X (XL100100)

Mọi trao đổi giữa điều phối và Team X đi qua thư mục này, và chỉ qua đây. Thư mục `.teamx` chỉ có ở repo `X*`; thư mục `.communication` chỉ có ở repo `EX*`.

- `inbox/` — **Cổng nhận:** thư/tài liệu Team X gửi tới điều phối.
- `outbox/` — **Cổng gửi:** thư điều phối gửi Team X.
- `decisions/` — nhật ký quyết định điều phối (DEC-###) của dự án, nội bộ.

## Quy ước
- Tệp `.md`, tên `<MÃ>-<số 3 chữ số>_<slug>.md` (ví dụ `TX-IN-001_yeu-cau.md`, `TX-OUT-001_bao-cao.md`, `DEC-005_ten.md`). Số tăng dần, không tái sử dụng, không sửa thư đã gửi (dùng `supersedes`).
- Front matter: `id, from, to, project, date, status, refs`.
- Commit/push cùng nhánh `dev` của `XL100100` (repo chính thức). **Không ghi bí mật** (khóa, mật khẩu, token).
- Không chuyển tiếp nguyên văn nội dung `.teamx` sang `EX*` (nơi `erddbke` đọc được); chỉ trích phần kỹ thuật cần thiết theo DEC-002.
