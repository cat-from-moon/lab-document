# Đóng góp

Cảm ơn bạn đã quan tâm đóng góp cho tài liệu học tập Diátaxis và
Docs-as-Code này.

## Yêu cầu

- Git.
- Python 3.10 trở lên để chạy MkDocs và Material for MkDocs.
- Node.js/npm nếu muốn chạy Markdown lint cục bộ.

Repository chưa có mã ứng dụng, dependency manifest, formatter hoặc bộ
unit test. Không cần chạy `pytest`; kiểm tra tài liệu bằng các lệnh bên dưới.

## Thiết lập môi trường

Clone repository và tạo môi trường Python ảo:

```powershell
git clone https://github.com/cat-from-moon/lab-document.git
cd lab-document
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install mkdocs-material
```

Trong Linux/macOS, kích hoạt môi trường bằng:

```bash
source .venv/bin/activate
```

## Kiểm tra thay đổi

Build website với cảnh báo được coi là lỗi:

```bash
mkdocs build --strict
```

Chạy website xem trước:

```bash
mkdocs serve
```

Markdown lint và kiểm tra liên kết được chạy trên GitHub Actions khi mở
Pull Request hoặc push lên `main`. Có thể chạy Markdown lint cục bộ bằng
`npx --yes markdownlint-cli2 "**/*.md"` nếu đã cài Node.js/npm.

## Quy trình Pull Request

1. Tạo branch riêng từ `main`.
2. Chỉnh sửa tài liệu ở đúng miền Diátaxis; cập nhật điều hướng trong
   `mkdocs.yml` nếu thêm trang.
3. Chạy `mkdocs build --strict` và xem trước bằng `mkdocs serve`.
4. Mở Pull Request mô tả mục tiêu, nội dung và kết quả kiểm tra.
5. Chờ CI và review hoàn tất trước khi merge.

Sử dụng Conventional Commits, ví dụ:

- `feat: add a new documentation tutorial`
- `fix: correct an installation instruction`
- `docs: clarify the reference page`

Cập nhật tài liệu khi thay đổi cấu hình hoặc quy trình được mô tả. Không
commit secret, tệp môi trường, thông tin xác thực, môi trường ảo hoặc
artifact build.
