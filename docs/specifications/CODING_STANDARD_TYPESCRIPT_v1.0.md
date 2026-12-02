# QUY TẮC VIẾT MÃ NGUỒN DÀNH CHO NGÔN NGỮ TYPESCRIPT
## TYPESCRIPT SYSTEM CODING STANDARD — LLM-NATIVE EDITION (5 TRỤC SỨC MẠNH & KIẾN TRÚC MICROSERVICE-FIRST CLIENT/SERVER) v1.0
### TẬP ĐOÀN CÔNG NGHỆ LYNX LOGIC — VĂN PHÒNG GIÁM ĐỐC CÔNG NGHỆ THÔNG TIN (CIO)

---

> [!IMPORTANT]
> **THÔNG TIN PHÁP QUY BAN HÀNH VĂN KIỆN:**
> - **Số hiệu văn kiện:** `20261202/QC-CIO-INFRA007/002`
> - **Phiên bản:** `v1.0` (Ban hành chính thức toàn hệ sinh thái — Hợp nhất Lõi Chung + 02 Hồ sơ Môi trường Client & Server Microservices)
> - **Mã dự án quản trị:** `INFRA_007` (`INFRA_007_SYSTEM_CODING_STANDARDS_GOVERNANCE`)
> - **Địa danh & Ngày ban hành:** **Thành phố Hồ Chí Minh, ngày 02 tháng 12 năm 2026**
> - **Trụ sở chính doanh nghiệp:** **Thành phố Hồ Chí Minh, Việt Nam**
> - **Cơ quan chủ trì thẩm định & ban hành:** Văn phòng Giám đốc Công nghệ Thông tin (CIO) — **Tiến sĩ Steve Jobs (Tiến sĩ Jobs)** & **Thạc sĩ Cindy Wang (Thư ký Wang)**
> - **Thẩm quyền phê duyệt:** Chủ tịch kiêm Tổng Giám đốc LYNX LOGIC — **Nguyễn Tổng (Nguyễn Cao Anh)** (Phê duyệt chính thức ngày 02/12/2026 tại Phiên làm việc số 03 Dự án `INFRA_007`)
> - **Phạm vi áp dụng:** Bắt buộc áp dụng cho toàn bộ các bộ phận, văn phòng và dự án có chức năng phát triển mã nguồn TypeScript (Client Microservices, Server Microservices và các gói hợp đồng dùng chung `packages/*`) thuộc hệ sinh thái công nghệ **LYNX LOGIC** (bao gồm nhưng không giới hạn: `CTO`, `TEAM X`, `RDAC`, `ARL`, `MRAC/OMRA`, `Văn phòng Maxwell` và `CIO`).
> - **Tài liệu đối chiếu đồng bộ:** Kế thừa tinh hoa kiến trúc Monorepo / Microservices từ **Quy tắc viết mã nguồn phía Client v1.0** và **Quy tắc viết mã nguồn phía Server v1.0**, đồng thời đồng bộ 100% triết lý LLM-Native và Mô hình 5 Trục Sức Mạnh với **Quy tắc viết mã nguồn dành cho ngôn ngữ Rust v1.0 (`20261202/QC-CIO-INFRA007/001`)** và **Bộ Quy tắc viết mã nguồn C++ LLM-Native Edition v2.0**.

---

## LỜI MỞ ĐẦU, TUYÊN NGÔN MICROSERVICE-FIRST & BẢN ĐỒ 05 TRỤC SỨC MẠNH

Trong hệ sinh thái công nghệ **LYNX LOGIC**, **TypeScript** là ngôn ngữ chủ lực ở cả tầng giao diện tương tác (**Client Microservices / Micro-Frontends**) lẫn tầng dịch vụ nghiệp vụ và cổng kết nối (**Server Microservices / BFF / API Gateways**), đóng vai trò cầu nối trực tiếp giữa người dùng cuối với các lõi tính toán hiệu năng cao viết bằng **Rust** và **C++**.

Theo chỉ đạo kiến trúc tối cao của **Nguyễn Tổng**, bộ quy tắc này xác lập **02 trụ cột bất biến**:
1. **Một Nguồn Chân Lý Duy Nhất (Single Source of Truth — SSOT):** Hợp nhất thành **01 văn bản chuẩn duy nhất** gồm **Phần Lõi chung** (áp dụng đồng nhất cho Client, Server và lớp hợp đồng `packages/contracts` — loại bỏ hoàn toàn tình trạng trùng lặp gần 90% và trôi dạt cấu hình của hai bản JS tiền lệ) kết hợp **02 Hồ sơ Môi trường Chạy tách biệt** (Mục C.1 cho **Client Microservices** và Mục C.2 cho **Server Microservices**).
2. **Kiến trúc Microservice-First Chủ đạo cho cả Client và Server:** Mọi kho mã nguồn TypeScript được quy hoạch thành các **Microservice độc lập theo miền nghiệp vụ** (nhiều workspace song song cho nhiều đội ngũ phát triển độc lập), cô lập hoàn toàn về phụ thuộc, lỗi và chu trình triển khai, triệt tiêu tuyệt đối nguy cơ thoái hóa thành *Distributed Monolith*.

### Bản Đồ 04 Nguyên Tắc LLM-Native Dẫn Đường

| Mã | Nguyên tắc | Định nghĩa thực thi trong TypeScript |
| :---: | :--- | :--- |
| **P1** | **Cục bộ hóa (Locality)** | Hiểu một tệp không phải lần theo chuỗi barrel `index.ts` hay global state ẩn. Một khái niệm — một tệp `kebab-case`. Named export 100% để tìm chính xác bằng `grep`. |
| **P2** | **Hiển thị, không ma thuật (Explicitness > Magic)** | Cấm `enum` cổ điển, cấm `namespace`, cấm decorator ma thuật ẩn, cấm ép kiểu mù `as` và `any`. Cú pháp tuân thủ `erasableSyntaxOnly` — thứ gì chạy lúc runtime đều hiện hữu rõ trong mã. |
| **P3** | **Trình biên dịch làm trọng tài (Compiler as Referee)** | `strict` + `noUncheckedIndexedAccess` + `exactOptionalPropertyTypes` + Branded Types + `assertNever` trên Discriminated Unions: khi sửa hợp đồng, `tsc --build` chỉ ra 100% điểm cần sửa thay vì để LLM tự đoán. |
| **P4** | **Đo được, tự động hóa được (Automated Gates)** | Định dạng, phân tích kiểu, chặn import ngang hàng giữa các microservice, ngân sách kích thước tệp/hàm, `CODEMAP.md` tất định và kiểm toán phụ thuộc được kiểm soát hoàn toàn bằng máy (local/CI), không tiêu tốn token LLM. |

### Bản Đồ 05 Trục Sức Mạnh TypeScript Hiện Đại

| Trục | Câu hỏi trung tâm | Nội dung trọng tâm |
| :---: | :--- | :--- |
| **1. Hiệu suất & Quản trị Tài nguyên (Performance)** | Hệ thống phản hồi nhanh, không nghẽn Event Loop, gọn bundle và build tăng dần nhanh đến đâu? | Non-blocking I/O, tra cứu $O(1)$, Connection Pool, Code Splitting & kiểm soát re-render, TypeScript Project References (`tsc --build`) |
| **2. An ninh, An toàn Biên & Bảo mật (Security & Boundary Safety)** | Hệ thống chống chịu dữ liệu độc hại tại biên runtime, lỗi bất đồng bộ và sự cố lan truyền giữa các microservice đến đâu? | Cấm `any`/ép kiểu mù, Zero-Trust biên runtime (`unknown` → `zod`/`valibot`), `no-floating-promises`, XSS/CSP & cấm lưu token trong `localStorage`, truy vết phân tán (`traceparent`, `x-request-id`), `pnpm audit` |
| **3. Đúng-bằng-thiết-kế (Correctness-by-Construction)** | Bao nhiêu lỗi nghiệp vụ và lệch hợp đồng bị chặn ngay tại thời điểm kiểm tra kiểu trước khi chạy? | `tsconfig` siêu chặt, Branded Types (`TenantId`, `OrderId`), Discriminated Unions + `assertNever`, lỗi cấu trúc `AppError`/`Result<T, E>`, RFC 7807 `ProblemDetails`, `bigint`/Decimal cho tài chính, hợp đồng có phiên bản & `IdempotencyKey` |
| **4. Biểu đạt & Kiến trúc API Chi phí Refactor Thấp (Expressiveness)** | Mã nguồn có nói đúng ý định miền nghiệp vụ và cho phép AI/kỹ sư refactor an toàn, ít xung đột không? | Kiểu trả về tường minh cho mọi hàm `export`, `as const` thay `enum`, cấm `export default` & barrel file nội bộ, đặt tên đồng bộ, một cách làm cho một việc |
| **5. Liên tác Hệ thống & Hợp đồng Đa tầng (System Interop)** | Client Microservices và Server Microservices giao tiếp an toàn với nhau và với lõi Rust/C++ tốt đến đâu? | Lớp hợp đồng `packages/contracts` (v1/v2), codegen `@generated` từ OpenAPI / Protobuf / Rust `ts-rs` / JSON Schema, ESM thuần (`"type": "module"`), ranh giới WASM & `napi-rs` |

---

# PHẦN A — CÁC QUY TẮC CƠ BẢN & NGÂN SÁCH LLM-NATIVE (LÕI CHUNG)

*(Nền tảng bắt buộc áp dụng đồng đều cho 100% mã nguồn TypeScript: Client Microservices, Server Microservices và các gói `packages/*`)*

## A.1 Triết Lý Thiết Kế Thống Nhất Hệ Sinh Thái
1. **Predictability > Convention:** Mọi quy tắc tồn tại để triệt tiêu độ bất định phải suy đoán, nhất quán với chuẩn **C++ LLM-Native v2.0** và **Rust LLM-Native v1.0** của LYNX LOGIC.
2. **Explicitness > Cleverness:** Ưu tiên mã thẳng, dễ đọc một lần là hiểu; tránh lạm dụng kiểu đệ quy phức tạp (*type-level gymnastics*) hay trừu tượng đa tầng không cần thiết.
3. **Consistency > Idiom:** Cùng một bài toán trong toàn Monorepo chỉ giải quyết theo đúng một mẫu thiết kế thống nhất.
4. **Chữ ký & Hợp đồng là tài liệu sống:** Tên tệp, tên hàm, chữ ký kiểu và schema `zod` phải tự truyền đạt đầy đủ ý định và ràng buộc biên mà không buộc người đọc hoặc AI Agent phải mở toàn bộ thân cài đặt.

## A.2 Ngân Sách Kích Thước & Độ Phức Tạp (Quantitative Budgets)

Ngân sách định lượng được đồng bộ 1-1 với chuẩn **Rust v1.0** để giữ mỗi tệp TypeScript nằm trong vùng tối ưu ngữ cảnh LLM ($\approx 2.800 - 3.800$ tokens/tệp với độ rộng dòng $\le 100$ cột):

| Chỉ số kiểm soát | Ngưỡng chuẩn bắt buộc | Công cụ kiểm soát | Hành động khi vượt ngưỡng |
| :--- | :---: | :--- | :--- |
| **Dòng mã thực mỗi tệp** *(không tính dòng trống, comment/JSDoc và tệp test `*.test.ts`/`*.spec.ts`)* | **$\le 350$ dòng** | `tools/check_code_budget.py` | Tách tệp theo khái niệm miền |
| **Trần tổng dòng vật lý mỗi tệp** *(không tính tệp test)* | **$\le 400$ dòng** | `tools/check_code_budget.py` | Tách tệp (tránh comment/JSX quá phình) |
| **Số dòng mỗi hàm / phương thức** | **$\le 50$ dòng** | ESLint `max-lines-per-function` | Tách hàm con đơn nhiệm |
| **Số dòng mỗi React Component thuần JSX** *(đã tách logic ra custom hook)* | **$\le 80$ dòng** | ESLint / Review | Tách sub-component có ngữ nghĩa |
| **Độ phức tạp nhận thức / nhánh (Cyclomatic / Cognitive Complexity)** | **$\le 15$** | ESLint `complexity` | Dùng return sớm, bảng tra, tách hàm |
| **Số tham số vị trí mỗi hàm** | **$\le 4$** | ESLint `max-params` | Gom thành 01 tham số object có kiểu đặt tên (`params: CreateOrderInput`) |
| **Số mục `export` mỗi tệp** *(ngoại trừ cổng `index.ts` của package)* | **$\le 15$ mục** | `tools/check_code_budget.py` | Tách module theo trách nhiệm |
| **Độ sâu lồng nhau (`if`/`for`/`switch`/`try`)** | **$\le 4$ tầng** | ESLint `max-depth` | Guard clause, return sớm, tách hàm |
| **Độ rộng dòng** | **$\le 100$ cột** | `.prettierrc.json` | Tự động định dạng |

**Quy định bổ sung về sạch mã nguồn:**
- **Cơ chế ngoại lệ có kiểm toán:** Mọi tệp hoặc hàm vượt ngân sách chỉ hợp lệ khi có dòng chú thích `// BUDGET-EXCEPTION: <lý do kỹ thuật ngắn gọn>` đặt ngay phía trên mục đó (hoặc trong 10 dòng đầu tệp). Script `tools/check_code_budget.py` tự động liệt kê toàn bộ ngoại lệ để kiểm toán định kỳ.
- **Cấm mã chết và mã bị chú thích vô hiệu hóa (comment-out code):** Xóa triệt để (lịch sử đã lưu trong Git); bật `noUnusedLocals` và `noUnusedParameters` ở mức lỗi cứng.
- **Tệp sinh tự động (`@generated`):** Mọi tệp sinh từ OpenAPI, Protobuf, GraphQL hay Rust `ts-rs` bắt buộc có dòng đầu `// @generated`, đặt trong thư mục `generated/` riêng biệt, không chỉnh sửa thủ công và được miễn kiểm tra ngân sách LOC.

## A.3 Quy Chuẩn Đặt Tên & Kỷ Luật Export (Naming & Export Discipline)

**Ngôn ngữ bắt buộc trong mã nguồn:** **Tiếng Anh chuẩn US** cho toàn bộ định danh, chú thích nội tuyến (`//`), tài liệu JSDoc (`/** ... */`) và thông điệp log — đồng bộ 100% với chuẩn Server v1.0, Client v1.0, C++ v2.0 và Rust v1.0 của LYNX LOGIC. Tài liệu quản trị, quyết định kiến trúc (ADR/DEC) và báo cáo điều hành viết bằng tiếng Việt.

| Đối tượng | Quy ước bắt buộc | Ví dụ đúng | Ví dụ cấm |
| :--- | :--- | :--- | :--- |
| **Workspace / Package** | `@lynx/<kebab-case>` | `@lynx/contracts`, `@lynx/order-service`, `@lynx/web-orders` | `@lynx/OrderService`, `order_srv` |
| **Tệp nguồn (`.ts`, `.tsx`)** | **`kebab-case` toàn cục** (kể cả React component) | `order-service.ts`, `order-table.tsx`, `use-order-query.ts` | `OrderTable.tsx`, `utils.ts`, `helpers.ts`, `common.ts`, `misc.ts` |
| **Tệp kiểm thử** | `<ten-tep>.test.ts(x)` hoặc `<ten-tep>.spec.ts(x)` | `order-service.test.ts`, `order-table.test.tsx` | `test1.ts`, `myTest.ts` |
| **Class, Type, Interface, React Component** | `PascalCase` (viết tắt coi như 1 từ) | `OrderService`, `HttpClient`, `OrderStatus`, `OrderTable` | `HTTPClient`, `IOrderService`, `TOrder`, `order_service` |
| **Hàm, phương thức, biến, tham số, hằng cục bộ** | `camelCase`; hàm bắt đầu bằng động từ cụ thể; mảng là danh từ số nhiều | `findOrderById`, `cleanPayload`, `products`, `allowedFields` | `get_data`, `process`, `d`, `tmp`, `val1` |
| **Biến boolean / hàm kiểm tra** | `camelCase` với tiền tố `is`/`has`/`can`/`should` | `isAuthenticated`, `hasPermission`, `canRetry` | `authenticated`, `flag`, `check` |
| **Custom React Hook** | `camelCase` bắt đầu bằng `use` | `useOrderList`, `useTenantContext` | `getOrderHook`, `orderState` |
| **Hằng số toàn cục, `as const` catalog, biến môi trường** | `UPPER_SNAKE_CASE` (biến môi trường gắn tiền tố `<APP>_`) | `MAX_POOL_SIZE`, `ORDER_STATUS`, `LYNX_ORDER_PORT` | `maxPoolSize` (toàn cục), `PORT` trần không tiền tố |
| **Tham số kiểu Generic** | `T` (nếu duy nhất) hoặc `T<MeaningfulName>` | `Result<TValue, TError>`, `PagedList<TItem>` | `Foo<A, B, C, D>` |
| **Tên bài kiểm thử (Test)** | Mô tả rõ `<subject> <condition> <expected>` | `'returns unauthorized when token is expired'` | `'test 1'`, `'works'` |

**Các quy tắc bắt buộc về tệp và Export:**
1. **`kebab-case` toàn cục cho tên tệp:** Áp dụng thống nhất cho cả `.ts` và `.tsx` nhằm triệt tiêu 100% xung đột phân biệt chữ hoa — chữ thường giữa Windows (`G:\` / NTFS) và Linux CI / Ubuntu WSL2 (`DESKTOP-V07OKEO`).
2. **Cấm tên tệp thùng rác & tên kiểu chung chung:** Cấm `utils.ts`, `helpers.ts`, `common.ts`, `misc.ts`, `shared.ts` (không có tên miền). Cấm tiền tố vô nghĩa `I...` (như `IUserService`), `T...` (trừ tham số generic). Gắn ngữ cảnh miền rõ ràng (`OrderConfig`, `AuthError`, `InventoryClient`).
3. **Cấm `export default`:** 100% mã nghiệp vụ dùng **named export** (`export function createOrder(...)`, `export const OrderTable = ...`) để mọi lần `grep` và tự động refactor đều định danh 1-1 chính xác. Ngoại lệ duy nhất được phép: tệp cấu hình công cụ hoặc file-based route bắt buộc theo đặc tả framework (ví dụ `vite.config.ts`, `eslint.config.mjs`, `page.tsx`).
4. **Cấm barrel file (`index.ts` re-export tràn lan) trong nội bộ ứng dụng:** Trong `apps/<client-ms>/src/` và `services/<server-ms>/src/`, luôn import trực tiếp từ tệp định nghĩa để bảo vệ tree-shaking, tránh vòng lặp import (`circular dependency`) và ngăn AI Agent phải đọc nhiều lớp chuyển tiếp. `index.ts` chỉ được phép tồn tại làm **01 cổng vào công khai duy nhất** ở gốc `src/index.ts` của một thư viện trong `packages/*`.
5. **Ngữ nghĩa đơn vị & thời gian:** Gắn đơn vị tường minh vào tên trường/biến (`timeoutMs`, `retryDelayMs`, `maxPayloadBytes`, `createdAtIso` / `createdAtEpochMs`). Danh sách viết tắt được phép thống nhất toàn Tập đoàn: `ctx`, `tx`, `id`, `req`, `res`, `db`, `idx`, `url`, `uri`, `dto`, `api`, `ui` và đơn vị chuẩn (`ms`, `us`, `ns`, `kb`, `mb`).

## A.4 Kiến Trúc Monorepo Microservice-First & Đồ Thị Phụ Thuộc (DAG)

Kiến trúc chủ đạo cho cả **Client** và **Server** trong hệ sinh thái LYNX LOGIC là **Monorepo / Microservices** — nhiều nhóm kỹ sư và AI Agent phát triển song song trên các workspace độc lập mà không giẫm chân lên nhau:

```text
<project-monorepo>/
├── pnpm-workspace.yaml               # Khai báo apps/*, services/*, packages/*
├── tsconfig.base.json                # Gốc siêu chặt kế thừa chung
├── tsconfig.json                     # Project References cho `tsc --build` song song
├── eslint.config.mjs                 # ESLint v9 Flat Config + chặn import chéo microservice
├── .prettierrc.json                  # Định dạng chuẩn LF, <= 100 cột
├── docs/
│   ├── specifications/               # Kiến trúc, luồng dữ liệu, sơ đồ giao tiếp microservice
│   ├── ai-context/                   # Nhật ký thay đổi kiến trúc CHANGELOG_YYYY_MM_DD.md
│   └── glossary.md                   # Từ điển ánh xạ thuật ngữ nghiệp vụ Việt ↔ Anh
├── packages/                         # TẦNG NỀN TẢNG DÙNG CHUNG (KHÔNG CHỨA NGHIỆP VỤ RIÊNG TỪNG SERVICE)
│   ├── contracts/                    # Hợp đồng phiên bản hóa (v1/, v2/): DTO, Zod Schemas, Event Payloads, Error Codes
│   ├── core/                         # Branded Types, Result/AppError, Telemetry/Tracing helpers (runtime-agnostic)
│   └── ui-kit/                       # Design System & Accessible UI Primitives (chỉ Client sử dụng)
├── apps/                             # CLIENT MICROSERVICES (MICRO-FRONTENDS / INDEPENDENT CLIENT WORKSPACES)
│   ├── shell/                        # Vỏ điều phối (Host: Routing cấp cao, Auth session, Error Boundaries, Event Bus)
│   ├── web-orders/                   # Client Microservice miền Đơn hàng (cổng dev & bundle độc lập)
│   └── web-inventory/                # Client Microservice miền Kho vận (cổng dev & bundle độc lập)
└── services/                         # SERVER MICROSERVICES (INDEPENDENT BACKEND SERVICES)
    ├── api-gateway/                  # Endpoint Gateway: AuthN, Rate Limit, Routing, W3C Trace Injection
    ├── order-service/                # Server Microservice Đơn hàng (entry point riêng, port riêng, DB/schema riêng)
    └── inventory-service/            # Server Microservice Kho vận (entry point riêng, port riêng, DB/schema riêng)
```

**Đồ thị phụ thuộc một chiều bắt buộc (Strict DAG — Chống Distributed Monolith):**

```text
                 packages/contracts (v1, v2)
                             │
                             ▼
                       packages/core
                       ╱           ╲
                      ▼             ▼
               packages/ui-kit      services/<server-ms-1>  (độc lập)
                      │             services/<server-ms-2>  (độc lập)
                      ▼
       apps/shell & apps/<client-ms-*> (độc lập)
```

**04 Bất biến Kiến trúc Microservice-First (Kiểm soát tự động bằng máy):**
1. **Cấm 100% import ngang hàng (Lateral Import Ban):**
   - `services/A` **tuyệt đối không được** import bất kỳ tệp nào từ `services/B`.
   - `apps/A` **tuyệt đối không được** import mã nội bộ từ `apps/B` (trừ giao thức nạp remote chuẩn đã khai báo ở `apps/shell`).
   - Vi phạm bị chặn cứng tại cả **ESLint (`no-restricted-imports`)** lẫn **`tools/check_code_budget.py`**.
2. **Cấm phụ thuộc ngược chiều:** `packages/contracts` và `packages/core` **tuyệt đối không** phụ thuộc vào `packages/ui-kit`, `apps/*`, `services/*` hay bất kỳ API riêng của DOM/Node.js.
3. **Giao tiếp liên-dịch-vụ chỉ qua Hợp đồng Công khai:** Mọi trao đổi giữa các microservice (Client ↔ Server, Server ↔ Server, Client ↔ Client) bắt buộc đi qua kiểu và schema phiên bản hóa tại `packages/contracts/`.
4. **Cô lập thư viện bên thứ ba:** Các SDK ngoài có API thiếu nhất quán phải được bọc qua một lớp adapter mỏng nội bộ (tương đương Mục A.6 chuẩn C++ v2.0 và Mục A.4 chuẩn Rust v1.0).

## A.5 Tài Liệu Hóa, `CODEMAP.md` & Đồng Bộ Ngữ Cảnh AI LYNX LOGIC
1. **Tiêu đề tệp bắt buộc (Top-of-file JSDoc):** Mọi tệp `.ts` / `.tsx` (trừ test và `@generated`) mở đầu bằng khối JSDoc ngắn gọn (1–4 dòng) nêu rõ mục đích tệp, trách nhiệm miền và bất biến chính:
   ```ts
   /**
    * Order creation domain service for the order-service microservice.
    * Enforces idempotency keys and publishes OrderCreatedV1 via outbox.
    */
   ```
2. **Tài liệu mục `export`:** Tập trung vào **vì sao / tiền điều kiện / mã lỗi có thể trả về**; không lặp lại thông tin tên và kiểu đã tự biểu đạt.
3. **Bộ thẻ chú thích cố định (grep được toàn tập đoàn — đồng bộ Rust v1.0):**
   - `// INVARIANT:` — bất biến cấu trúc hoặc nghiệp vụ bắt buộc duy trì.
   - `// WHY:` — lý do của một lựa chọn thiết kế không hiển nhiên.
   - `// TODO(<TASK-ID>):` — việc tồn đọng bắt buộc gắn mã công việc (`ORDER-012`, `INFRA-007`, `ISSUE-45`...); **cấm tuyệt đối `TODO` mồ côi**.
   - `// BUDGET-EXCEPTION:` — giải trình ngoại lệ ngân sách kích thước (Mục A.2).
   - `// SECURITY:` — giải trình cơ chế kiểm soát bảo mật tại điểm nhạy cảm (sanitize, CSP, RLS, chữ ký webhook).
4. **Bản đồ mã tự sinh tất định (`CODEMAP.md`):** Mỗi workspace (`apps/*`, `services/*`, `packages/*`) duy trì tệp `CODEMAP.md` do `tools/gen_codemap.py` sinh tự động (liệt kê đường dẫn tương đối, tiêu đề JSDoc đầu tệp và danh sách ký hiệu `export`), commit vào Git và kiểm chứng bằng `--check` trong CI. Xuất **tất định 100%** (sắp xếp từ điển cố định, không ghi timestamp) để triệt tiêu xung đột Git merge khi nhiều AI Agent làm việc song song.
5. **Đồng bộ 03 thư mục ngữ cảnh chuẩn LYNX LOGIC:** Bắt buộc duy trì đồng bộ theo mỗi thay đổi kiến trúc tại `docs/specifications/`, `docs/ai-context/` (`CHANGELOG_YYYY_MM_DD.md`) và `docs/glossary.md`.

## A.6 Toolchain, Chính Sách Khóa Phiên Bản & Quản Trị Phụ Thuộc
1. **Trình quản lý gói & Chuẩn Module:**
   - Thống nhất toàn hệ sinh thái sử dụng **`pnpm`** (khai báo `"packageManager": "pnpm@..."` trong `package.json` gốc, commit `pnpm-lock.yaml` và chạy CI bắt buộc với `--frozen-lockfile`) để triệt tiêu hoàn toàn *phantom dependencies*.
   - Mọi workspace bắt buộc khai báo **`"type": "module"`** (ESM thuần); **cấm tuyệt đối** CommonJS (`require`, `module.exports`, `__dirname` chưa chuẩn hóa).
2. **Chính sách Khóa Phiên bản (Không khóa cứng một bản cũ trong Phần Lõi):**
   - Mọi dự án TypeScript **bắt buộc** khóa phiên bản runtime và trình biên dịch qua `engines` trong `package.json`, tệp `.nvmrc` (hoặc `.node-version`) và `pnpm-lock.yaml`.
   - **Dự án khởi tạo mới:** Khuyến nghị **TypeScript $\ge$ 5.8+** (hỗ trợ `erasableSyntaxOnly`) và **Node.js LTS hiện hành ($\ge$ 22 LTS / 24 LTS)**.
   - **Dự án kế thừa/đang vận hành:** Được phép khai báo phiên bản cụ thể tại Phụ lục dự án nhưng phải có kế hoạch nâng cấp theo vòng đời LTS.
3. **Quản trị phụ thuộc tập trung (`pnpm` catalog):**
   - Khai báo phiên bản thư viện dùng chung tập trung tại `pnpm-workspace.yaml` (`catalog:`) để tránh lệch phiên bản giữa các microservice trong cùng Monorepo.
   - Đánh giá nghiêm ngặt giấy phép (MIT/Apache-2.0/ISC), tình trạng bảo trì, kích thước bundle (với Client) và số lượng phụ thuộc bắc cầu trước khi thêm gói mới.

---

# PHẦN B — 05 TRỤC SỨC MẠNH TYPESCRIPT HIỆN ĐẠI (LÕI CHUNG)

## TRỤC 1: HIỆU SUẤT & QUẢN TRỊ TÀI NGUYÊN (PERFORMANCE & RESOURCE EFFICIENCY)

1. **Bất đồng bộ không chặn & Độ phức tạp tra cứu $O(1)$:**
   - Sử dụng `async`/`await` cho mọi tác vụ I/O; với các tác vụ độc lập, gom thực thi song song có giới hạn đồng thời (bounded concurrency hoặc `Promise.all` / `Promise.allSettled`) thay vì `await` tuần tự trong vòng lặp `for` gây thác nước độ trễ (N+1 waterfall).
   - Ưu tiên `Map` / `Set` (tra cứu $O(1)$) thay cho quét mảng `.find()`/`.includes()` lặp trong vòng lặp hoặc dùng plain object làm từ điển khóa động (tránh prototype pollution và de-optimization của V8 hidden classes).
2. **Tránh cấp phát & biến đổi thừa trên đường nóng (Hot-Path):**
   - Khởi tạo một lần và tái sử dụng tài nguyên nặng (HTTP Agent/Client, DB Pool, `RegExp`, `Intl.DateTimeFormat`/`NumberFormat`, compiled validator); cấm khởi tạo lặp bên trong từng request hoặc từng chu kỳ render.
   - Giữ hình dạng đối tượng ổn định (consistent object shape — không dùng toán tử `delete obj.prop` trên hot-path) để động cơ JS (V8) giữ tối ưu inline cache.
3. **Tối ưu tốc độ biên dịch cho Monorepo đa Microservice:**
   - Bật **TypeScript Project References** (`"composite": true`, `"incremental": true`) và chạy `tsc --build` để chỉ biên dịch/kiểm tra kiểu cho các workspace có thay đổi và phụ thuộc liên quan — giữ vòng phản hồi cục bộ dưới vài giây cho cả kỹ sư lẫn AI Agent.
4. **Đo kiểm Hiệu năng Bắt buộc:**
   - Mọi tối ưu hóa trên đường nóng (chuyển cấu trúc dữ liệu, memo hóa, worker offloading, nén payload) bắt buộc có số liệu đo kiểm trước — sau (Vitest `bench`, Lighthouse/Web Vitals cho Client, k6/autocannon cho Server) kèm chú thích `// WHY: hot-path`.

---

## TRỤC 2: AN NINH, AN TOÀN BIÊN & BẢO MẬT (SECURITY & BOUNDARY SAFETY)

> [!CAUTION]
> **BẢN CHẤT AN NINH CỐT TỬ CỦA TYPESCRIPT:** Hệ kiểu của TypeScript **bị xóa hoàn toàn lúc chạy (compile-time erasure)**. Mọi kiểu khai báo mà không đi kèm bộ xác thực dữ liệu thực lúc chạy tại biên ngoài chỉ là **ảo giác an toàn**.

1. **Chặn Tuyệt đối `any` và Ép Kiểu Mù (`as`):**
   - Khóa cứng ở mức lỗi (`error`) trong ESLint: `@typescript-eslint/no-explicit-any`, `@typescript-eslint/no-unsafe-assignment`, `@typescript-eslint/no-unsafe-call`, `@typescript-eslint/no-unsafe-member-access`, `@typescript-eslint/no-unsafe-return`, `@typescript-eslint/no-unsafe-argument`.
   - **Cấm tuyệt đối** ép kiểu hai bước (`as unknown as TargetType`), toán tử khẳng định khác null (`!`), và `@ts-ignore`. Trường hợp cực hiếm cần tắt kiểm tra kiểu vì lỗi định nghĩa thư viện ngoài chỉ được phép dùng `@ts-expect-error` kèm mô tả rõ ràng `// WHY: <chi tiết + mã issue>`.
2. **Xác Thực Biên Runtime Zero-Trust Bắt Buộc (`unknown` → Schema Validation):**
   - **100% dữ liệu đi vào từ biên ngoài** — bao gồm HTTP body/query/params/headers, phản hồi từ microservice khác (Zero-Trust nội bộ), biến môi trường (`process.env`), `JSON.parse()`, thông điệp Queue/Event Bus, URL params, `postMessage` — bắt buộc có kiểu đầu vào là **`unknown`** và được phân tích hợp lệ qua **Schema Validation** trước khi đi vào tầng nghiệp vụ.
   - **Thư viện chuẩn hóa Tập đoàn:** **`zod`** làm chuẩn mặc định (tích hợp liền mạch với OpenAPI và AI Agent); cho phép **`valibot`** trong các Client Microservice có ngân sách bundle siêu nhỏ (khai báo rõ tại Phụ lục dự án).
   - **Single Source of Truth cho Kiểu & Schema:** Suy xuất kiểu TypeScript trực tiếp từ schema (`export type CreateOrderInput = z.infer<typeof createOrderInputSchema>`) thay vì viết tay hai lần.
3. **Kỷ Luật Bất Đồng Bộ An Toàn (Zero Unhandled Rejections):**
   - Bật cứng `@typescript-eslint/no-floating-promises`, `@typescript-eslint/no-misused-promises`, `@typescript-eslint/await-thenable`, `@typescript-eslint/require-await`.
   - Mọi Promise bắt buộc được `await`, trả về cho nơi gọi, hoặc xử lý lỗi tường minh. Mọi thao tác I/O mạng đều phải truyền `AbortSignal` (`AbortSignal.timeout(ms)` hoặc `AbortController`) để không bao giờ treo vô hạn.
4. **Bảo Vệ Bí Mật & Kiểm Soát Cấu Hình:**
   - Đọc và xác thực toàn bộ biến môi trường `<APP>_*` bằng schema `zod` tại đúng **01 điểm khởi động (`config.ts`)** theo cơ chế **fail-fast** (thiếu hoặc sai kiểu thì dừng khởi động tức thì).
   - Cấm tuyệt đối bí mật, khóa API, mật khẩu, JWT thực trong mã nguồn, test, commit, log hoặc bundle phía Client (chỉ biến công khai gắn tiền tố rõ ràng như `VITE_PUBLIC_*` mới được đưa vào mã Client).
5. **Lan Truyền Ngữ Cảnh Truy Vết Phân Tán (Distributed Tracing):**
   - Mọi yêu cầu xuyên suốt hệ thống Microservice (Client Microservice → API Gateway → Server Microservices → Event Bus) bắt buộc lan truyền đồng bộ:
     + `traceparent` (chuẩn W3C Trace Context),
     + `x-request-id` (định danh từng yêu cầu HTTP),
     + Ngữ cảnh thuê bao & người dùng đã xác thực (`tenantId`, `userId`) — tuyệt đối chỉ lấy từ token đã xác minh chữ ký tại biên, cấm tin header tự khai từ Client.
6. **Phòng Thủ Chủ Động Chuỗi Cung Ứng (Supply-Chain Security):**
   - Bắt buộc chạy `pnpm audit --audit-level=high` trong CI, khóa `pnpm-lock.yaml` với `--frozen-lockfile`, vô hiệu hóa lifecycle script tự chạy không cần thiết từ gói ngoài (`ignore-scripts` / `onlyBuiltDependencies` của pnpm), và chạy quét bí mật (secret scanning) tại pre-commit/CI.

---

## TRỤC 3: ĐÚNG-BẰNG-THIẾT-KẾ (CORRECTNESS-BY-CONSTRUCTION)

1. **Bộ Cờ `tsconfig.base.json` Siêu Chặt (Trình Biên Dịch Làm Trọng Tài — P3):**
   - Bắt buộc kích hoạt đồng thời:
     + `"strict": true` (bao gồm `noImplicitAny`, `strictNullChecks`, `strictFunctionTypes`, `strictBindCallApply`, `strictPropertyInitialization`, `useUnknownInCatchVariables`),
     + `"noUncheckedIndexedAccess": true` (mọi truy cập `arr[i]` hoặc `record[key]` có kiểu `T | undefined` — triệt tiêu hàng loạt lỗi `TypeError: Cannot read properties of undefined`),
     + `"exactOptionalPropertyTypes": true` (phân biệt rõ "thiếu trường" với "trường có giá trị `undefined`"),
     + `"noImplicitOverride": true`,
     + `"noPropertyAccessFromIndexSignature": true`,
     + `"verbatimModuleSyntax": true` (bắt buộc `import type` cho nhập kiểu thuần),
     + `"isolatedModules": true`,
     + `"erasableSyntaxOnly": true` (chặn cứng cú pháp sinh mã runtime ẩn như `enum`, `namespace`, parameter properties).
2. **Branded Types Bắt Buộc Cho Định Danh Nghiệp Vụ (Tương Đương Newtype Rust v1.0):**
   - Tại ranh giới hàm công khai (`export`) và hợp đồng `packages/contracts`, **cấm truyền `string` hay `number` trần** cho các định danh miền khác nhau; bắt buộc dùng Branded Types (chi phí runtime bằng 0):
     ```ts
     declare const brandSymbol: unique symbol;
     export type Brand<TValue, TBrand extends string> = TValue & { readonly [brandSymbol]: TBrand };

     export type TenantId = Brand<string, 'TenantId'>;
     export type OrderId = Brand<string, 'OrderId'>;
     export type UserId = Brand<string, 'UserId'>;
     export type IdempotencyKey = Brand<string, 'IdempotencyKey'>;
     ```
   - Nhờ đó, truyền nhầm `OrderId` vào vị trí `TenantId` bị `tsc` chặn ngay tại thời điểm biên dịch.
3. **Discriminated Unions & Kiểm Tra Đầy Đủ (`Exhaustive Check`):**
   - Mô hình hóa trạng thái nghiệp vụ, sự kiện và phản hồi bằng **Discriminated Unions** (gắn trường phân biệt `kind` hoặc `type` / `status`), kết hợp hàm `assertNever` và quy tắc ESLint `@typescript-eslint/switch-exhaustiveness-check`:
     ```ts
     export function assertNever(value: never): never {
       throw new Error(`Unhandled discriminated union member: ${JSON.stringify(value)}`);
     }
     ```
   - Khi thêm một trạng thái mới vào hợp đồng, trình biên dịch chỉ ra 100% nhánh `switch` cần cập nhật trong cả Client lẫn Server Microservices.
4. **Kiến Trúc Xử Lý Lỗi Có Cấu Trúc & Chuẩn RFC 7807:**
   - **Mọi khối `catch (err: unknown)`** phải thu hẹp kiểu tường minh trước khi đọc `err` (`err instanceof AppError`, `err instanceof Error`); cấm nuốt lỗi âm thầm (khối `catch` rỗng phải bị lint chặn trừ khi có `// WHY:` chứng minh an toàn).
   - **Tầng nghiệp vụ:** Sử dụng lớp lỗi phân lớp có cấu trúc (`AppError` mang mã lỗi ổn định `<APP>_ERR_*`, `httpStatus`, `isOperational`, `cause`) hoặc kiểu kết quả tường minh `Result<TValue, TError>` (`{ readonly ok: true; readonly value: TValue } | { readonly ok: false; readonly error: TError }`) cho các miền logic phân nhánh cao.
   - **Biên HTTP giữa Microservice và Client:** Trả về chuẩn **`ProblemDetails` (RFC 7807)** đồng bộ 100% với **Rust v1.0** (`type`, `title`, `status`, `detail`, `instance`, `code`, `requestId`); **tuyệt đối không** lộ stack trace, câu SQL, tên bảng, đường dẫn nội bộ hay PII trong `detail`.
5. **Chính Xác Số Học Tài Chính & Kỹ Thuật:**
   - **Cấm tuyệt đối kiểu `number` (IEEE-754 float64)** cho tiền tệ, đơn giá, thuế, tồn kho thập phân và tính toán kế toán — bắt buộc biểu diễn bằng **số nguyên theo đơn vị nhỏ nhất** (`bigint` hoặc số nguyên an toàn kèm hậu tố đơn vị như `amountMinorUnitsVnd`, `weightGrams`) hoặc thư viện số thập phân chính xác (`decimal.js`) truyền qua JSON dạng **chuỗi thập phân chuẩn hóa** (`"125000.50"`).
   - Ngoại lệ duy nhất cho `number`: tọa độ đồ họa/UI, tọa độ GPS, biểu đồ thống kê, và mô phỏng khoa học đã khai báo rõ miền bài toán.
6. **Hợp Đồng Phiên Bản Hóa & Tính Lũy Đẳng Phân Tán (`IdempotencyKey`):**
   - Mọi hợp đồng trong `packages/contracts/` đặt dưới không gian phiên bản tường minh (`v1/`, `v2/`). Nâng cấp hợp đồng bắt buộc tuân theo chiến lược **Expand-and-Contract** (chỉ thêm trường tùy chọn hoặc mở phiên bản mới, không phá vỡ trường cũ đột ngột) để từng Client và Server Microservice có thể triển khai độc lập.
   - Mọi thao tác ghi quan trọng hoặc sự kiện liên-dịch-vụ bắt buộc gắn `IdempotencyKey` để chống xử lý trùng khi retry mạng.

---

## TRỤC 4: BIỂU ĐẠT & KIẾN TRÚC API CHI PHÍ REFACTOR THẤP (EXPRESSIVENESS)

1. **Chữ Ký Tường Minh Tại Mọi Bề Mặt Công Khai:**
   - Bắt buộc khai báo tường minh kiểu tham số và kiểu trả về cho **mọi hàm và phương thức `export`** (`@typescript-eslint/explicit-module-boundary-types`). Suy luận kiểu chỉ dùng cho biến cục bộ và callback nội bộ.
2. **Cấm `enum` Cổ Điển & `namespace` — Chuẩn Hóa `as const`:**
   - **Cấm hoàn toàn** từ khóa `enum`, `const enum` và `namespace` của TypeScript (vi phạm tính hiển thị P2 và không tương thích `erasableSyntaxOnly` / Node.js Type Stripping).
   - Thay thế thống nhất bằng đối tượng bất biến `as const` + kiểu union trích xuất:
     ```ts
     export const ORDER_STATUS = {
       PENDING: 'PENDING',
       CONFIRMED: 'CONFIRMED',
       DISPATCHED: 'DISPATCHED',
     } as const;
     export type OrderStatus = (typeof ORDER_STATUS)[keyof typeof ORDER_STATUS];
     ```
3. **Phân Định Rõ `type` vs. `interface` & Bất Biến Mặc Định:**
   - Dùng **`type`** cho Union, Intersection, Branded Type, Mapped Type, chữ ký hàm và kiểu suy xuất từ Zod (`z.infer`).
   - Dùng **`interface`** cho hợp đồng hình dạng đối tượng/lớp có thể triển khai (`implements`).
   - Ưu tiên `readonly` và `ReadonlyArray<T>` trên DTO, props React và đối tượng trạng thái miền để triệt tiêu lỗi đột biến ngầm (accidental mutation).
4. **Kỷ Luật `import type` & Sắp Xếp Nhập Khẩu Nhất Quán:**
   - Bắt buộc dùng `import type { ... }` cho mọi nhập khẩu chỉ phục vụ kiểm tra kiểu (`verbatimModuleSyntax: true`).
   - Nhóm import theo thứ tự cố định cách nhau 1 dòng trống: (1) Node built-ins (`node:*`), (2) thư viện ngoài (`zod`, `react`), (3) gói nội bộ Monorepo (`@lynx/contracts`, `@lynx/core`, `@lynx/ui-kit`), (4) đường dẫn tương đối trong cùng microservice (`./...`).
5. **Một Cách Làm Cho Một Việc & Chọn Mô Hình Phù Hợp:**
   - Trong cùng một hệ thống, chỉ tồn tại **một cách duy nhất** cho mỗi tác vụ hạ tầng (validation, HTTP client, logging, state fetching, testing).
   - Chọn mô hình lập trình theo bản chất miền: **Functional thuần (pure functions + immutable data)** cho biến đổi dữ liệu/domain logic và React hooks; **OOP/Factory Pattern** (kế thừa chuẩn Client/Server v1.0) cho thành phần quản lý vòng đời tài nguyên, adapter mạng/CSDL hoặc đa hình runtime rõ ràng; không ép buộc kế thừa sâu (> 2 cấp).

---

## TRỤC 5: LIÊN TÁC HỆ THỐNG & HỢP ĐỒNG ĐA TẦNG (SYSTEM INTEROP & PORTABILITY)

1. **Hợp Đồng Đa Ngôn Ngữ Tự Sinh (`@generated`) Với Rust v1.0 & C++ v2.0:**
   - Khi Server Microservice viết bằng **Rust** (theo `20261202/QC-CIO-INFRA007/001`) hoặc **C++** (theo chuẩn C++ v2.0), hợp đồng dữ liệu phải xuất từ một đặc tả chuẩn duy nhất (**OpenAPI 3.1**, **Protobuf `.proto`**, **JSON Schema** hoặc **Rust `ts-rs`**) để sinh tự động kiểu TypeScript và schema vào `packages/contracts/src/generated/` (gắn dòng đầu `// @generated`), kiểm chứng sai lệch trong CI.
   - Không viết tay lại DTO trên TypeScript khi đã có nguồn đặc tả máy đọc được từ Backend Rust/C++.
2. **Định Dạng Tuần Tự Hóa An Toàn Xuyên Ngôn Ngữ:**
   - Mọi thời điểm truyền qua JSON/HTTP dùng chuỗi **ISO-8601 UTC** (`"2026-12-02T08:30:00.000Z"`).
   - Số nguyên 64-bit (`i64`/`u64` vượt `Number.MAX_SAFE_INTEGER = 2^53 - 1`, ví dụ Snowflake ID hoặc số tiền đơn vị nhỏ lớn) truyền qua JSON bắt buộc dưới dạng **chuỗi** và chuyển sang `bigint` hoặc Branded string tại tầng schema `zod`.
3. **Giao Tiếp Hiệu Năng Cao Với Tầng Hệ Thống (WASM & Node-API):**
   - Tác vụ mật mã, xử lý ảnh/tín hiệu, phân tích nhị phân nặng phía Client chạy qua **WebAssembly (WASM biên dịch từ Rust/C++)** trong **Web Worker** để giữ main thread ở 60 FPS.
   - Tác vụ tính toán nặng phía Server liên kết trực tiếp với Rust qua **`napi-rs`** (cô lập sau lớp adapter TypeScript có schema kiểm soát ranh giới) hoặc gọi qua gRPC/HTTP sang microservice Rust chuyên trách.

---

# PHẦN C — 02 HỒ SƠ MÔI TRƯỜNG CHẠY TÁCH BIỆT (RUNTIME PROFILES — MICROSERVICE-FIRST)

## C.1 HỒ SƠ MÔI TRƯỜNG CLIENT (CLIENT MICROSERVICES / MICRO-FRONTENDS / REACT + VITE)

*(Áp dụng cho `apps/shell`, `apps/<client-ms-*>` và `packages/ui-kit`)*

1. **Kiến Trúc Client Microservices (Shell + Independent Micro-Apps):**
   - Mỗi miền nghiệp vụ phía Client được tổ chức thành một **Client Microservice độc lập** (`apps/<client-ms-*>`) với `package.json`, cấu hình build Vite, cổng dev và chu trình kiểm thử/triển khai riêng; được điều phối tích hợp qua vỏ **`apps/shell`** (Host — thông qua Module Federation hoặc kiến trúc micro-app routing được phê duyệt).
   - **Cô lập lỗi bắt buộc (Fault Isolation):** Mọi điểm nạp Client Microservice trong `apps/shell` bắt buộc bọc trong **React Error Boundary** kèm Fallback UI thân thiện và nút thử lại, ghi nhận telemetry lỗi — đảm bảo 01 phân hệ Client sập **tuyệt đối không** gây trắng trang toàn ứng dụng.
   - **Giao tiếp liên-Client-Microservice:** Chỉ được phép thông qua **Typed Event Bus** (định nghĩa sự kiện trong `packages/contracts`), **URL / Query State**, hoặc **Read-only Shell Context** (phiên đăng nhập, theme, locale). **Cấm tuyệt đối** chia sẻ mutable global state (như Redux/Zustand store viết chung trực tiếp) giữa hai Client Microservice khác nhau.
   - **Luồng xử lý nội bộ chuẩn (kế thừa & chuẩn hóa từ Client v1.0):**
     `UI/UX Components` → `Routes / Feature Entry` → `Controller / Custom Hooks` → `Service / Client SDK` → `Model / Zod Schema` → `Networks (Fetch / HTTP Client)`.
2. **Quản Trị Trạng Thái & Vòng Đời Mạng (State & Lifecycle Discipline):**
   - **Tách bạch rành mạch:**
     + *Server State* (dữ liệu từ API): Quản lý tập trung bằng bộ đệm chuẩn (như TanStack Query) với query key có cấu trúc gắn `tenantId` và chính sách `staleTime` rõ ràng — không sao chép dữ liệu API vào `useState` + `useEffect` thủ công.
     + *Client UI State* (modal, bộ lọc tạm, form): Giữ cục bộ nhất có thể (URL state cho trạng thái chia sẻ được; state cục bộ cho trạng thái nhất thời).
   - **Hủy yêu cầu khi unmount:** Mọi gọi mạng bất đồng bộ bắt buộc nhận và truyền `AbortSignal` để triệt tiêu race condition và rò rỉ bộ nhớ khi chuyển trang/gỡ component.
   - **Kỷ luật `useEffect`:** Chỉ dùng `useEffect` để đồng bộ với hệ thống bên ngoài React (DOM, WebSocket, subscription, timer) và luôn có hàm cleanup tường minh; cấm dùng `useEffect` để tính toán dữ liệu suy dẫn (derived state).
3. **Ngân Sách Bundle, Shared Singletons & Core Web Vitals:**
   - Mọi tuyến đường (route) và Client Microservice nạp động qua **Code Splitting** (`React.lazy` + `Suspense`).
   - Chia sẻ singleton có kiểm soát phiên bản (`react`, `react-dom`, router, `@lynx/ui-kit`) theo đúng `pnpm` catalog để tránh tải trùng nhiều bản React vào trình duyệt.
   - Mục tiêu hiệu năng thực địa cho mỗi Client Microservice: Initial JS bundle sau nén Gzip/Brotli **$\le 200\text{ KB}$** (cảnh báo CI khi vượt), **LCP $\le 2.5\text{s}$**, **INP $\le 200\text{ms}$**, **CLS $\le 0.1$**.
4. **An Ninh Trình Duyệt & Khả Năng Tiếp Cận (Browser Security & Accessibility):**
   - **Chống XSS & CSP:** Cấm `dangerouslySetInnerHTML`, `innerHTML`, `eval`, `new Function`, `javascript:` URL. Nếu buộc phải hiển thị HTML giàu định dạng phải qua bộ lọc chuẩn (`DOMPurify` với cấu hình allow-list chặt) kèm chú thích `// SECURITY:`. Mọi Client Microservice vận hành tuân thủ **Content-Security-Policy (CSP)** không dùng `unsafe-inline` / `unsafe-eval`.
   - **Bảo vệ Phiên & Token:** **Cấm tuyệt đối** lưu Access Token, Refresh Token hay dữ liệu nhạy cảm trong `localStorage` hoặc `sessionStorage` (dễ bị đánh cắp qua XSS). Ưu tiên mô hình **BFF + Cookie `HttpOnly; Secure; SameSite=Lax/Strict`** kết hợp cơ chế chống CSRF.
   - **Accessibility (WCAG 2.1 AA):** Dùng thẻ HTML ngữ nghĩa (`<button>`, `<nav>`, `<main>`), điều hướng bàn phím đầy đủ, thuộc tính `aria-*` chính xác trên mọi component trong `packages/ui-kit`.

---

## C.2 HỒ SƠ MÔI TRƯỜNG SERVER (SERVER MICROSERVICES / NODE.JS ESM)

*(Áp dụng cho `services/api-gateway` và toàn bộ `services/<server-ms-*>`) *

1. **Kiến Trúc Server Microservices Bất Biến:**
   - **Quy tắc 1-1-1:** Mỗi Server Microservice (`services/<server-ms-*>`) là một đơn vị triển khai hoàn chỉnh gồm:
     + **01 tệp khởi chạy (`src/main.ts`) độc lập** lắng nghe trên cổng HTTP/gRPC riêng (đọc từ `<APP>_PORT`),
     + **01 kho dữ liệu / schema độc lập (Database-per-Service)** — **cấm tuyệt đối** Service A truy vấn trực tiếp vào bảng CSDL thuộc quyền sở hữu của Service B (mọi dữ liệu cần dùng phải lấy qua API hợp đồng hoặc bản sao đồng bộ qua Event Bus),
     + **Cấu trúc phân tầng nội bộ đồng bộ (kế thừa Server v1.0):**
       `src/config/`, `src/gateways/` (Endpoint Gateways), `src/routes/`, `src/controllers/`, `src/services/`, `src/models/` (Schemas/Repositories), `src/middlewares/`, `src/networks/` (Clients gọi microservice khác), `src/sql/` (tệp SQL > 25 dòng).
     + Luồng xử lý chuẩn: `Endpoint Gateways` → `Routes` → `Controller` → `Service` → `Model` → `Networks`.
2. **Bảo Vệ Event Loop & Quản Trị Tài Nguyên:**
   - **Cấm 100% API đồng bộ chặn Event Loop (`*Sync`):** Cấm `fs.readFileSync`, `crypto.pbkdf2Sync`, `child_process.execSync`, nén/giải nén đồng bộ sau pha bootstrap. Chặn biểu thức chính quy có nguy cơ **ReDoS** (catastrophic backtracking).
   - **Offloading tác vụ CPU-bound:** Mọi xử lý nặng CPU (> 10ms liên tục trên main thread) phải chuyển sang Node.js `Worker Threads` hoặc giao cho Server Microservice viết bằng **Rust / C++**.
   - **Connection Pool & Bounded Resources:** Khởi tạo duy nhất một lần lúc bootstrap với giới hạn `max` connection, `idleTimeoutMs`, `connectionTimeoutMs` tường minh; cấu hình giới hạn kích thước request body tối đa (ví dụ $\le 1\text{ MB}$ mặc định) để chống tấn công cạn kiệt RAM.
3. **Sức Sống Dịch Vụ & Tắt Hệ Thống An Toàn (Health Probes & Graceful Shutdown):**
   - Mọi Server Microservice **bắt buộc** cung cấp đầy đủ 03 điểm cuối vận hành chuẩn hóa:
     + `GET /healthz` (*Liveness Probe* — kiểm tra tiến trình còn sống, không gọi DB),
     + `GET /readyz` (*Readiness Probe* — kiểm tra sẵn sàng kết nối DB/Queue/phụ thuộc cốt lõi để Load Balancer điều hướng lưu lượng),
     + `GET /metrics` (*Observability* — xuất chỉ số Prometheus / OpenTelemetry: độ trễ p50/p95/p99, tỷ lệ lỗi, Event Loop lag, kích thước pool).
   - **Graceful Shutdown bắt buộc:** Bắt tín hiệu `SIGTERM` và `SIGINT` → chuyển `/readyz` sang không sẵn sàng → ngừng nhận kết nối mới (`server.close()`) → chờ hoàn tất các request đang xử lý trong khung thời gian giới hạn (ví dụ 15–30 giây) → đóng sạch DB pool, Redis, Queue producer/consumer → thoát với mã `0`. Bắt `unhandledRejection` và `uncaughtException` để ghi log khẩn cấp và kích hoạt tắt an toàn (không để tiến trình chạy tiếp ở trạng thái hỏng).
4. **Khả Năng Chịu Lỗi Liên-Dịch-Vụ (Inter-Service Resilience):**
   - Mọi lời gọi HTTP/gRPC sang microservice khác bắt buộc có:
     + **Timeout tường minh ngắn** (`AbortSignal.timeout`),
     + **Retry có Exponential Backoff + Jitter** (tối đa 2–3 lần, **chỉ áp dụng** cho lỗi tạm thời 5xx/mạng và **chỉ cho thao tác có tính lũy đẳng / kèm `IdempotencyKey`**),
     + **Circuit Breaker** để cắt mạch sớm khi dịch vụ đích suy giảm, tránh hiệu ứng domino sập dây chuyền,
     + **Transactional Outbox Pattern + Idempotent Consumer** cho phát/nhận sự kiện bất đồng bộ qua Message Broker (Kafka/NATS/RabbitMQ).
5. **Ghi Log Có Cấu Trúc & Quan Sát Hệ Thống (Structured Logging):**
   - Thống nhất sử dụng **`pino`** xuất JSON có cấu trúc; **cấm tuyệt đối** `console.log`, `console.error`, `console.debug` trong mã sản phẩm (khóa cứng bằng ESLint `no-console`).
   - Trường bắt buộc trên mọi bản ghi log yêu cầu: `timestamp`, `level`, `service`, `trace_id`, `request_id`, `tenant_id` (nếu có), `duration_ms`, `msg`.
   - Cấu hình bắt buộc `redact` của `pino` để tự động che mọi trường nhạy cảm (`authorization`, `cookie`, `password`, `token`, `secret`, `apiKey`).
6. **An Toàn Truy Xuất Dữ Liệu & Bảo Mật API:**
   - 100% truy vấn SQL/NoSQL dùng tham số hóa (parameterized queries) hoặc Query Builder an toàn kiểu; cấm ghép chuỗi đầu vào. Truy vấn SQL vượt quá **25 dòng** tách ra tệp `src/sql/<ten-truy-van>.sql` (đồng bộ Rust v1.0).
   - Phân trang bằng **Cursor Pagination** trên tập dữ liệu lớn (tránh `OFFSET` sâu); khóa nhiều bản ghi theo thứ tự cố định chống deadlock.
   - Bắt buộc xác thực (AuthN) & kiểm tra phân quyền theo đối tượng/thuê bao (AuthZ / Row-Level Security) tại tầng Service/DAL; bật Rate Limiting, Helmet security headers và CORS allow-list tường minh (cấm `origin: '*'` đi kèm `credentials: true`); ánh xạ mọi lỗi ra **RFC 7807 `ProblemDetails`**.

---

# PHẦN D — CỔNG NGHIỆM THU TỰ ĐỘNG, QUY TRÌNH LLM & CHÍNH SÁCH CHUYỂN TIẾP

## D.1 Nguồn Cấu Hình Tự Động Duy Nhất (Single Source of Truth)

Toàn bộ gói cấu hình chuẩn kế thừa từ một gốc duy nhất và bộ công cụ kiểm tra tự động được Văn phòng CIO đóng gói, xác thực và công bố tại:
- Bản gốc quản trị dự án: `INFRA_007/04_IAC_&_CONFIGURATIONS/typescript_coding_standard_v1.0/`
- Kho công khai cho các văn phòng LYNX LOGIC: `_PUBLIC_FOR_ALL_OFFICES/ENTERPRISE_CODEBASE_STANDARDS/TYPESCRIPT_v1.0/config_bundle/`

**Kiến trúc kế thừa cấu hình một gốc (Zero Duplication):**
- `tsconfig.base.json` (Lõi siêu chặt) $\longrightarrow$ kế thừa sạch sang `tsconfig.client.json` (Client Microservices), `tsconfig.server.json` (Server Microservices) và `tsconfig.shared.json` (gói `packages/contracts`, `packages/core` không dính DOM/Node).
- `eslint.config.mjs` (ESLint v9 Flat Config + `strictTypeChecked` + quy tắc chặn import chéo microservice).
- `.prettierrc.json` (LF, 100 cột, singleQuote, trailingComma).
- `pnpm-workspace.yaml` (quy hoạch `apps/*`, `services/*`, `packages/*`).
- `tools/check_code_budget.py`, `tools/gen_codemap.py` và `ci_gate.sh`.

Mọi ngoại lệ `// eslint-disable-next-line <rule>` bắt buộc chỉ đích danh tên quy tắc và đi kèm giải trình `-- WHY: <lý do>` trên cùng dòng; cấm tắt toàn bộ file (`/* eslint-disable */`).

## D.2 Cổng Nghiệm Thu Bắt Buộc (07 Bước Tự Động Local/CI)

Mọi Pull Request / ORDER có thay đổi mã nguồn TypeScript chỉ được nghiệm thu khi vượt qua 100% chuỗi lệnh tự động sau (không tiêu tốn token LLM):

```bash
# 1. Định dạng chuẩn (Prettier: LF, <= 100 cột)
pnpm exec prettier --check .

# 2. Kiểm tra kiểu tăng dần toàn Monorepo (Project References)
pnpm exec tsc --build --pretty false

# 3. Phân tích tĩnh nghiêm ngặt có nhận thức kiểu (0 warnings, chặn import chéo microservice)
pnpm exec eslint . --max-warnings=0

# 4. Bộ kiểm thử đơn vị & hợp đồng (Vitest / Node test runner)
pnpm -r test

# 5. Kiểm tra ngân sách LLM-Native, ranh giới microservice, kebab-case, TODO & CODEMAP tất định
python3 -I tools/check_code_budget.py
python3 -I tools/gen_codemap.py --check

# 6. Kiểm toán bảo mật chuỗi cung ứng (CVE mức High/Critical)
pnpm audit --audit-level=high

# 7. Kiểm tra bất biến bảo mật đặc thù dự án (nếu dự án có script riêng)
# python3 -I tools/check_security_invariants.py
```

## D.3 Quy Trình Làm Việc Tiết Kiệm Token Cho AI Agent
1. **Đọc có chọn lọc theo ranh giới Microservice:** AI Agent chỉ nạp `CODEMAP.md` của đúng microservice mục tiêu và `packages/contracts/CODEMAP.md` — không đọc tràn lan toàn bộ Monorepo.
2. **Hợp đồng trước, cài đặt sau (Contract-First + P3):** Sửa schema/kiểu trong `packages/contracts/` trước, chạy `tsc --build` để trình biên dịch liệt kê 100% vị trí cần cập nhật trên các Client & Server Microservices bị ảnh hưởng, rồi sửa tuần tự.
3. **Sửa cục bộ chính xác:** Tệp $\le 350$ dòng mã thực, không barrel file nội bộ và named export 100% cho phép thay thế cục bộ tin cậy với chi phí token đầu ra tối thiểu.
4. **Vòng kiểm tra ngắn:** Chạy `tsc --build` và `eslint` trên phạm vi workspace vừa sửa trước khi chạy cổng 07 bước toàn Monorepo; khi nhiều lỗi, gom nhóm theo mã lỗi TS/ESLint (tối đa 20 dòng đầu), không dán log dài vào ngữ cảnh.

## D.4 Chính Sách Chuyển Tiếp Áp Dụng (Incremental Ratchet)
- **Mã nguồn mới (100%):** Mọi kho mã nguồn, Client Microservice, Server Microservice và gói TypeScript khởi tạo mới kể từ ngày **02/12/2026** bắt buộc tuân thủ đầy đủ 100% Bộ quy tắc này ngay từ commit đầu tiên.
- **Mã nguồn hiện hữu (bao gồm các dự án đang chuyển đổi từ JavaScript Client/Server v1.0 sang TypeScript):** Áp dụng cơ chế chuẩn hóa cuốn chiếu (**Incremental Ratchet**) theo từng microservice trong các đợt công việc (ORDER/Sprint) kế tiếp; không tạm dừng tiến độ bàn giao sản phẩm nhưng mọi tệp mới hoặc phần mã chỉnh sửa mới bắt buộc đạt chuẩn và ghi nhận rõ ngoại lệ chuyển tiếp bằng `// BUDGET-EXCEPTION:`.

---

# PHỤ LỤC A — MẪU TÙY BIẾN ÁP DỤNG THAM CHIẾU: MONOREPO FULL-STACK MICROSERVICES LYNX LOGIC

*(Phụ lục này minh họa cách một dự án cụ thể kế thừa Quy chuẩn Lõi ở Phần A–D và khai báo thông số miền riêng mà không làm phình Quy chuẩn cấp Tập đoàn)*

### A.1 Thông Số Dự Án Mẫu (`<PROJECT_CODE>`)
- **Phiên bản khóa:** `Node.js 22.22.x LTS` (`.nvmrc`), `pnpm 10.x` (`packageManager`), `TypeScript 5.8.x`.
- **Tiền tố cấu hình & Mã lỗi:** `<APP>_*` (ví dụ `LYNX_ORDER_PORT`, `LYNX_ORDER_DB_URL`, `LYNX_ORDER_ERR_DUPLICATE_KEY`).
- **Tổ chức Workspace:**
  - `packages/contracts` (`@lynx/contracts`) — kế thừa `tsconfig.shared.json`, xuất schema Zod `v1/` và mã lỗi chuẩn.
  - `packages/core` (`@lynx/core`) — kế thừa `tsconfig.shared.json`, xuất Branded Types, `AppError`, `Result`, `assertNever`.
  - `packages/ui-kit` (`@lynx/ui-kit`) — kế thừa `tsconfig.client.json`, xuất bộ UI primitives chuẩn WCAG AA.
  - `apps/shell`, `apps/web-orders`, `apps/web-inventory` — kế thừa `tsconfig.client.json`, chạy trên các cổng dev độc lập (`5100`, `5101`, `5102`).
  - `services/api-gateway`, `services/order-service`, `services/inventory-service` — kế thừa `tsconfig.server.json`, chạy trên các cổng độc lập (`8000`, `8001`, `8002`) với CSDL/schema riêng biệt.

### A.2 Cấu Trúc Mẫu Một Server Microservice (`services/order-service/`)
```text
services/order-service/
├── package.json                      # "name": "@lynx/order-service", "type": "module"
├── tsconfig.json                     # extends ../../tsconfig.server.json
├── CODEMAP.md                        # Tự sinh tất định bởi tools/gen_codemap.py
└── src/
    ├── main.ts                       # Entry point duy nhất + Graceful Shutdown + cổng riêng
    ├── config/order-config.ts        # Zod fail-fast cho LYNX_ORDER_*
    ├── gateways/http-server.ts       # Khởi tạo server, /healthz, /readyz, /metrics, RFC 7807
    ├── routes/order-routes.ts        # Định tuyến phiên bản /api/v1/orders
    ├── controllers/order-controller.ts # Bóc tách input unknown -> zod -> gọi Service
    ├── services/order-service.ts     # Nghiệp vụ lõi, IdempotencyKey, Outbox
    ├── models/order-repository.ts    # Truy vấn CSDL riêng của order-service
    ├── networks/inventory-client.ts  # HTTP/gRPC client có timeout + retry + circuit breaker
    ├── middlewares/trace-context.ts  # Bắt buộc traceparent, x-request-id, auth context
    └── sql/list-orders-cursor.sql    # Truy vấn > 25 dòng tách riêng
```

### A.3 Cấu Trúc Mẫu Một Client Microservice (`apps/web-orders/`)
```text
apps/web-orders/
├── package.json                      # "name": "@lynx/web-orders", "type": "module"
├── tsconfig.json                     # extends ../../tsconfig.client.json
├── vite.config.ts                    # Cấu hình bundle độc lập + shared singletons
├── CODEMAP.md                        # Tự sinh tất định bởi tools/gen_codemap.py
└── src/
    ├── main.tsx                      # Entry độc lập (dev) hoặc mount adapter cho apps/shell
    ├── routes/orders-routes.tsx      # Code-split routes + Error Boundary
    ├── controllers/use-order-list.ts # Custom hook điều phối Server State + AbortSignal
    ├── services/order-api-service.ts # Gọi Gateway + xác thực phản hồi qua @lynx/contracts
    ├── models/order-view-model.ts    # Ánh xạ DTO -> View Model bất biến
    ├── networks/http-client.ts       # Fetch wrapper gắn traceparent & x-request-id
    └── ui/order-table.tsx            # Component giao diện thuần (<= 80 dòng JSX)
```

### A.4 Quy Trình Tích Hợp Nhanh (05 Phút) Cho Dự Án Mới
1. Sao chép trọn bộ gói cấu hình từ `_PUBLIC_FOR_ALL_OFFICES/ENTERPRISE_CODEBASE_STANDARDS/TYPESCRIPT_v1.0/config_bundle/` vào thư mục gốc Monorepo.
2. Cài đặt devDependencies chuẩn (`typescript`, `eslint`, `@eslint/js`, `typescript-eslint`, `prettier`, `vitest`) bằng `pnpm add -Dw ...`.
3. Khởi tạo `docs/specifications/`, `docs/ai-context/`, `docs/glossary.md` và chạy `python3 -I tools/gen_codemap.py`.
4. Chạy `bash ci_gate.sh` để xác nhận xanh 7/7 cổng trước commit đầu tiên.

---

*Ban hành chính thức tại **Thành phố Hồ Chí Minh, ngày 02 tháng 12 năm 2026**.*  
**VĂN PHÒNG GIÁM ĐỐC CÔNG NGHỆ THÔNG TIN (CIO) — TẬP ĐOÀN CÔNG NGHỆ LYNX LOGIC**  
**Tiến sĩ Steve Jobs (Tiến sĩ Jobs)** — Giám đốc Văn phòng CIO  
**Thạc sĩ Cindy Wang (Thư ký Wang)** — Thư ký Văn phòng CIO
