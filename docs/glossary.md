# Từ điển miền (glossary) — XL100100

Ánh xạ thuật ngữ nghiệp vụ tiếng Việt sang định danh tiếng Anh duy nhất. Mọi mã, tên bảng, tên test dùng đúng các tên này.
Nguồn: `20261202/QC-CIO-INFRA007/001`, Phụ lục A.3.

| Thuật ngữ nghiệp vụ | Định danh Rust chuẩn | Bảng / Tham chiếu CSDL |
| :--- | :--- | :--- |
| Lệnh sản xuất | `work_order` / `WorkOrder` | `work_orders` |
| Phôi tấm (tồn kho phôi) | `sheet_stock` / `SheetStock` | `sheet_stocks` |
| Bản vẽ cắt CNC (nesting) | `nesting_drawing` / `NestingDrawing` | `nesting_drawing_details` |
| Cây BOM | `bom_tree` / `BomTree` | `bom_items` |
| Cá thể hóa chi tiết `#1..#Q` | `serialized_part` / `SerializedPart` | `serialized_parts` |
| Nghiệm thu KCS | `qc_inspection` / `QcInspection` | `qc_inspections` |
| Kiện hàng đa cấp | `package` / `Package` | `packages` |
| Xé kiện | `unpack` | thao tác (động từ) |
| Container | `container` / `Container` | `containers` |
| Xuất xưởng | `dispatch` | `fn_aggregate_dispatch_package` |
| Bàn giao e-POD | `epod` / `Epod` | `scan_stage = SITE_RECEIVING` |
| Nhật ký quét logistics | `logistics_scan_log` | `logistics_scan_logs` |
| Chi nhánh / Tenant | `branch_id` / `tenant_id` | newtype `BranchId`, `TenantId` |

## Định hướng hệ thống
Sẽ có microservice quản trị rủi ro, phát hiện gian lận và thiệt hại theo quy trình tự động (chưa làm). Chi tiết: repo `XH100100`, `docs/specifications/ROADMAP_RISK_FRAUD_SERVICE.md`.

## Thuật ngữ quản trị
| Thuật ngữ nghiệp vụ | Định danh | Ghi chú |
| :--- | :--- | :--- |
| Quản thủ Hạ tầng | `infra_custodian` / `InfraCustodian` (`INFRA_CUSTODIAN`) | Trông giữ máy chủ và CSDL; không phải cấp quản trị trong ứng dụng |
