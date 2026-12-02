---
id: DEC-002
from: coordinator
to: all-tiers
project: XH100100, XJ100100, XL100100
date: 2026-12-02
status: open
refs: [DEC-001]
---
# DEC-002 — Luồng mã nguồn: EX* là cầu nối, X* là mã chính thức

**Quyết định (theo chỉ đạo của Nguyễn Tổng):**
1. Agent lập trình chỉ viết mã trong `EXH/EXJ/EXL100100` (GitHub `erddbke`). Mã ở `EX*` **chưa phải** mã chính thức.
2. Mã chính thức chỉ nằm ở `XH/XJ/XL100100` (GitHub `nguyencaoanh9898`). Chỉ điều phối được ghi vào `X*`.
3. Mục đích: cách ly tài khoản `erddbke` khỏi mã nguồn chính thức. `erddbke` và Agent **không có** quyền truy cập repo `X*`, không giữ khóa/token của `nguyencaoanh9898`.

**Quy trình thăng cấp (promotion):**
`Agent push EX* → RPT-### trong outbox → điều phối pull EX*, rà soát (build/test/clippy, kiểm tra bí mật, đối chiếu DEC/DOCS) → nếu đạt, điều phối đưa mã vào X* (nhánh dev) bằng commit của điều phối → ghi kết quả vào thư mục decisions/ và hồi đáp Agent qua inbox`.
Mã không đạt: trả lại bằng DIR mới nêu lỗi cụ thể, không tự sửa im lặng.

**Hệ quả:**
- Mọi thứ đặt trong `EX*` (kể cả `.communication/inbox`) được coi là **nhìn thấy được bởi erddbke**. Chỉ thị phải tự chứa đủ, chỉ trích phần đặc tả Agent cần; không dán toàn văn `DOCS/`; không đưa mật khẩu, khóa, thông tin định danh khách hàng ngoài mức cần.
- `X*/.communication/decisions/` nằm trong repo chính thức nên có thể chứa nhận xét rà soát nội bộ.
- Lịch sử git của `EX*` không được merge nguyên vào `X*`; đưa nội dung qua, không kéo remote `erddbke` vào repo `X*`.
