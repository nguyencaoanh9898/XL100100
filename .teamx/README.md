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

## Lệnh giao việc chuyên môn (ORDER) — quy tắc từ 2026-12-02
Phiên điều hành XH100100 (điều phối chính) giao việc chuyên môn bằng tệp `.md` đặt trong thư mục con `orders/` của thư mục này.

**Tên tệp:** `ORDER_<năm>_<tháng>_<ngày>_<giờ>_<phút>_<giây>_<múi giờ>_<thứ tự lệnh>_<dự án nhận lệnh>_<tên lệnh>.md`
- Thời gian theo giờ máy tại thời điểm ban hành, 2 chữ số (trừ năm 4 chữ số). Múi giờ viết `GMT+7`.
- `<thứ tự lệnh>` là số tăng dần 3 chữ số trong cùng thư mục `orders/`, không tái sử dụng.
- `<dự án nhận lệnh>` là tên dự án mà lệnh dành cho, đúng tên thư mục (ví dụ `EXH100100`, `XJ100100`); phải trùng tên phiên nhận lệnh ghi ở trường `to` trong phần đầu tệp.
- `<tên lệnh>` là slug ngắn không dấu, nối bằng dấu gạch ngang.
- Ví dụ: `ORDER_2026_12_02_12_06_40_GMT+7_001_XL100100_scaffold-workspace.md`

**Xử lý:** thực hiện theo thứ tự tên tệp (cũ trước). Không sửa tệp ORDER đã ban hành; muốn đổi thì ban hành ORDER mới có `supersedes`. Báo cáo kết quả theo nơi quy định ở phần đầu tệp này.
