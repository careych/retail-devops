# Tiến độ triển khai

Theo dõi các bước trong [HUONG_DAN_TRIEN_KHAI.md](../HUONG_DAN_TRIEN_KHAI.md). Cập nhật lần cuối: 2026-12-22.

| Bước | Trạng thái | Bằng chứng |
|---|---|---|
| 0. Công cụ trên máy | Một phần | `.venv` Python 3.11 (uv): `pytest -q` 33 passed, `ruff check src tests scripts` sạch. Databricks CLI chưa cài. |
| 1. Databricks Free Edition | Một phần | 1.1 có URL workspace. 1.2 xong ngày 2026-12-22: `setup_landing.sql` chạy trên Serverless Starter Warehouse, `SHOW VOLUMES` trả về 1 dòng `retail_landing` / `orders_raw`. 1.3 (token) để đến khi làm được Bước 4.5. |
| 2.1 Repo GitHub | Xong | Repo public `careych/retail-devops` |
| 2.2 `workspace.host` | Xong | `host: https://dbc-f883ae89-96e1.cloud.databricks.com`; `scripts/preflight.py` OK |
| 2.3 Push code | Chưa làm | Bộ code của lớp nằm ở commit local `4e02cde`, chưa lên origin |
| 2.4 Environments | Một phần | `staging` và `prod` đã tạo, `prod` có Required reviewers. Chưa xác nhận rule `main` / `v*`. |
| 2.5 Bảo vệ nhánh `main` | Chưa làm | Thêm check `test`, `bundle-validate` sau khi CI chạy lần đầu |
| 3. Định danh OIDC | Xong | `GITHUB_SUB_PREFIX = repo:careych@293941323/retail-devops@1505101469` (repo dùng immutable subject claim). Giảng viên báo đã thêm vào trust policy của role lớp; chưa tự kiểm tra trên AWS. |
| 4. Tài nguyên AWS | Đang chờ | Chờ giảng viên thống nhất tên bucket, tên secret và quyền trong tài khoản lớp |
| 5–11 | Chưa làm | |

## Bước tiếp theo

1. Bước 2.3: push lên `main`, rồi làm 2.4 (rule của `prod`) và 2.5 (bảo vệ nhánh sau khi CI chạy lần đầu).
2. Trong lúc chờ giảng viên về Bước 4: làm Bước 6 (deploy và chạy thử dev từ máy local, không cần AWS).
