---
id: DEC-001
from: coordinator
to: all-tiers
project: XH100100, XJ100100, XL100100
date: 2026-12-02
status: open
refs: []
---
# DEC-001 — Danh sách vai trò RBAC chuẩn: 6 vai trò

**Quyết định:** bộ vai trò chuẩn toàn hệ thống gồm 6 giá trị, khớp `fn_set_session_context` trong `00004_enterprise_rls_policies_and_audit.sql` (bản thực thi trong DB là nguồn chân lý):

`BKE_SUPER_ADMIN`, `BKE_ENGINEER`, `BKE_PLANT_OPERATOR`, `BKE_MAINTENANCE_TECH`, `BKE_AUDITOR`, `BKE_BUILDING_MANAGER`

**Căn cứ:** DB chấp nhận 6; tài liệu XJ100100 và XL100100 đều dùng cả 6. Chỉ `sdk_typescript/src/types/common.ts:10` (DOCS của XH) và tài liệu Security ghi 5 vai trò, thiếu `BKE_BUILDING_MANAGER`.

**Hệ quả:**
- `XH`: `bke-security` chỉ chấp nhận đúng 6 giá trị này; giá trị khác → từ chối trước khi chạm DB.
- `XJ`/`XL`: SDK và mọi enum vai trò phải có đủ 6 giá trị; coi định nghĩa 5 vai trò trong SDK tham chiếu là lỗi thời.
- Đổi danh sách này sau này phải qua DEC mới.
