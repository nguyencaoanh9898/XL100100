---
id: ORDER-002
from: coordinator (XH100100)
to: Phiên điều hành XL100100
project: XL100100
date: 2026-12-03
status: open
refs: [DEC-025]
---
# ORDER-002 — Áp dụng quy định không viết cứng giá trị có thể thay đổi

Yêu cầu của Nguyễn Tổng 03/12/2026. Đọc `docs/specifications/SUPPLEMENT_NO_HARDCODE.md`.

1. Khi rà soát và thăng cấp mã từ repo cầu nối, chạy `python3 -I ../XH100100/tools/refactor_kit/check_no_hardcode.py .`; còn vi phạm thì không thăng cấp.
2. Mọi script, tài liệu cấu hình và `.gitignore` của repo này tuân thủ quy định (`!.env.example`).
3. Ghi kết quả vào `REPORT` của đợt thăng cấp.
