# Quy định dự án: không viết cứng giá trị có thể thay đổi

Yêu cầu của Nguyễn Tổng ngày 03/12/2026. Bắt buộc cho mọi dự án BKE2026001, mọi ngôn ngữ, gồm cả script Python, shell, Docker và cấu hình build. Bổ sung cho chuẩn của CIO, không sửa văn bản chuẩn.

## 1. Nguyên tắc
Đường dẫn (link, URL, địa chỉ IP, tên miền), cổng, khóa, username, mật khẩu dịch vụ, mã định danh ứng dụng (Client ID), email, đường dẫn thư mục máy và mọi giá trị có thể thay đổi theo môi trường, máy hoặc thời gian **không được viết trong mã**. Mã chỉ tham chiếu tới nơi khai báo.

## 2. Khai báo ở đâu
| Loại giá trị | Nơi khai báo | Vào git? |
| :--- | :--- | :---: |
| Bí mật: mật khẩu, khóa riêng, token, mã truy cập, chuỗi kết nối có mật khẩu | Biến môi trường, `.env` trên máy, hoặc tệp bí mật ngoài repo có quyền hạn chế | **Không** |
| Giá trị theo môi trường, không bí mật: URL, cổng, host, username dịch vụ, Client ID, đường dẫn | `.env` (không commit) kèm mẫu `.env.example` đủ tên biến; hoặc tệp `config/` theo môi trường | Chỉ mẫu hoặc `config/` |
| Hằng số theo chuẩn bên ngoài: địa chỉ khóa công khai và `issuer` của nhà cung cấp danh tính, dải địa chỉ theo RFC | Một tệp `config/` được commit, có ghi nguồn. **Biến môi trường không được ghi đè** địa chỉ và `issuer` dùng để xác thực | Có |
| Đường dẫn RPC | Lấy từ mã sinh ra từ `.proto`, không gõ lại chuỗi | Có |
| Ứng dụng web, di động | Chỉ giá trị công khai (`.env` của web, `config/<flavor>.json` với `--dart-define-from-file`). **Không đặt bí mật ở phía client**, vì người dùng đọc được | Tùy loại |

## 3. Cách đọc cấu hình
- Kiểm hợp lệ khi khởi động; thiếu giá trị bắt buộc thì dừng với thông báo nêu **tên biến**, không in giá trị.
- Không đặt giá trị mặc định cho bí mật. Giá trị mặc định không bí mật, nếu cần, nằm trong tệp cấu hình, không nằm trong mã.
- `.gitignore` chặn `.env`, `.env.*` và cho phép `!.env.example`.
- Script Python: đọc từ biến môi trường hoặc tệp cấu hình cạnh script; đường dẫn trong repo tính tương đối từ vị trí script. Đầu script ghi nơi khai báo cấu hình.

## 4. Kiểm bằng máy
`python3 -I tools/check_no_hardcode.py .` nằm trong cổng nghiệm thu. Còn vi phạm thì không đạt, không sao lưu `main`, không thăng cấp.
- Công cụ không in giá trị tìm được.
- Mã test được dùng giá trị giả (`example.com`, địa chỉ nội bộ máy); bí mật thật bị cấm cả trong test.
- Ngoại lệ một dòng: chú thích `NOHARDCODE-OK: <lý do>`; mỗi ngoại lệ phải được liệt kê và giải trình trong báo cáo, người điều phối duyệt.
- Công cụ dò theo mẫu nên có thể sót; người rà soát vẫn đọc mã. Cấm né bằng cách ghép chuỗi hay mã hóa giá trị.
