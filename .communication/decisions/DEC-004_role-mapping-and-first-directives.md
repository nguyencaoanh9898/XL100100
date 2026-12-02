---
id: DEC-004
from: coordinator
to: all-tiers
project: XH100100, XJ100100, XL100100
date: 2026-12-02
status: open
refs: [DEC-001, DEC-002, DEC-003]
---
# DEC-004 — Ánh xạ vai trò Client→RLS; phát hành chỉ thị đầu cho 3 Agent

**Ánh xạ chuẩn (6 UserRole → 6 vai trò RLS):** `EXEC→BKE_SUPER_ADMIN`, `ENG→BKE_ENGINEER`, `MFG→BKE_PLANT_OPERATOR`, `FIELD→BKE_MAINTENANCE_TECH`, `SCM→BKE_AUDITOR`, `SALES→BKE_AUDITOR`. `BKE_BUILDING_MANAGER` không gắn workspace nào (giả định: vai trò phía chủ tòa nhà/digital twin — **cần xác minh** với `DOCS/` XH).

**Rủi ro mở (chuyển XH):** `SCM` và `SALES` cùng dùng `BKE_AUDITOR` (thiên về chỉ đọc). Các RPC ghi của SCM (`ScanInventoryBarcode`, giao dịch kho) có thể bị RLS từ chối. Việc ghi tại XH phải kiểm tra bằng harness; nếu bị chặn, mở DEC mới đề xuất vai trò `BKE_SCM_MANAGER`/`BKE_SALES_REP` (blueprint XL đã kiến nghị ở v1.1). Đến khi đó BFF chỉ cho SCM/SALES các RPC đọc.

**Chỉ thị phát hành (02/12/2026):**
- Cả 3 EX*: `DIR-000` quy tắc thường trực (Python local; GPU LYNX-SERVER-03; báo cáo mục "Tận dụng Python/GPU").
- EXH: `DIR-001` (workspace Rust + bke-proto). EXJ: `DIR-001` (khung BFF + `gateway.proto` + adapter Mock). EXL: `DIR-001` (monorepo + shared_contracts + transport_adapter).
- `gateway.proto` do XJ làm chủ; XL là bên tiêu thụ. Khi EXJ báo cáo, điều phối rà soát rồi mới cho EXL dùng.
- Ràng buộc trung thực về GPU: tác vụ cargo/tsc/vitest không dùng GPU; RPT phải nêu rõ việc nào dùng GPU và bằng chứng.
