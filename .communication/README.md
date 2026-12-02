# .communication — Giao thức điều phối TEAM X (BKE2026001)

**Điều phối chính:** phiên chat điều hành (Claude) cho bộ ba `XH100100` (Rust Data Service) · `XJ100100` (BFF) · `XL100100` (Client).
**Agent lập trình:** làm việc qua bộ `EXH100100` ↔ `XH100100`, `EXJ100100` ↔ `XJ100100`, `EXL100100` ↔ `XL100100`.

## Cấu trúc
- `X*/.communication/decisions/` — quyết định điều phối (DEC-###), hợp đồng liên tầng.
- `EX*/.communication/inbox/` — chỉ thị của điều phối gửi Agent (DIR-###). **Agent chỉ đọc thư mục này.**
- `EX*/.communication/outbox/` — báo cáo/câu hỏi của Agent gửi điều phối (RPT-### / Q-###). **Điều phối đọc thư mục này.**
- `EX*/.communication/archive/` — thư đã hoàn tất.

## Quy ước tệp
Tên: `<MÃ>-<số 3 chữ số>_<slug-ngắn>.md`, ví dụ `DIR-001_scaffold-workspace.md`. Số tăng dần theo từng thư mục, không tái sử dụng, không sửa nội dung thư đã gửi (muốn đổi thì gửi thư mới có `supersedes`).

Mỗi tệp mở đầu bằng front matter:
```
---
id: DIR-001
from: coordinator | agent
to: agent | coordinator
project: XH100100        # tầng bị tác động
date: YYYY-MM-DD
status: open | in-progress | done | blocked | superseded
refs: [DEC-001]
---
```
Thân thư: **Mục tiêu · Phạm vi (file/crate được phép đụng) · Tiêu chí nghiệm thu (lệnh kiểm chứng) · Ràng buộc**. Agent trả lời bằng RPT-### nêu: đã làm gì, bằng chứng (đầu ra lệnh), việc còn lại, điểm lệch so với chỉ thị.

## Kỷ luật
- Không đưa bí mật (mật khẩu, khóa, token) vào thư. Tài liệu `DOCS/` là Tuyệt mật, chỉ tham chiếu bằng đường dẫn, không dán toàn văn.
- `DOCS/` chỉ đọc (Điều 3). Mã nguồn nằm ngoài `DOCS/`.
- Thư mục này **được commit và push lên GitHub** để Agent ở máy khác đồng bộ qua `git pull`/`git push`. Vì vậy tuyệt đối không ghi bí mật vào đây.
- Mâu thuẫn giữa các tầng do điều phối quyết; vấn đề vượt thẩm quyền chuyển lên Nguyễn Tổng.

## Cổng Team X (chỉ repo X*)
Giao tiếp với Team X nằm ở `.communication/.teamx/` — `inbox/` (cổng nhận) và `outbox/` (cổng gửi). Xem `.teamx/README.md`.
