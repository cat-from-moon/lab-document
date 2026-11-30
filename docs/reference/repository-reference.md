# Tham chiếu repository

Trang này mô tả những interface và lệnh có thật trong repository. Đây là
repository tài liệu, không phải package phần mềm: không có public API,
CLI sản phẩm, cấu hình ứng dụng, HTTP endpoint hoặc OpenAPI specification.

## Cấu trúc nội dung

| Đường dẫn | Vai trò |
| --- | --- |
| `README.md` | Giới thiệu repository và hướng dẫn Quickstart. |
| `CONTRIBUTING.md` | Thiết lập môi trường, kiểm tra tài liệu và quy trình Pull Request. |
| `CHANGELOG.md` | Nhật ký thay đổi theo Keep a Changelog. |
| `SECURITY.md` | Trạng thái phiên bản hỗ trợ và hướng dẫn báo cáo bảo mật. |
| `docs/index.md` | Trang chủ và điểm vào bốn miền Diátaxis. |
| `docs/tutorials/` | Hướng dẫn học tập theo từng bước. |
| `docs/how-to/` | Hướng dẫn hoàn thành tác vụ cụ thể. |
| `docs/reference/` | Nội dung tra cứu. |
| `docs/explanation/` | Bối cảnh và giải thích thiết kế. |
| `mkdocs.yml` | Cấu hình tên site, theme và navigation. |
| `.github/workflows/docs-ci.yml` | Kiểm tra tài liệu và điều kiện deploy. |

## Lệnh tài liệu

| Lệnh | Tác dụng |
| --- | --- |
| `python -m pip install mkdocs-material` | Cài MkDocs và Material theme. |
| `mkdocs build --strict` | Build site; cảnh báo MkDocs làm build thất bại. |
| `mkdocs serve` | Chạy máy chủ xem trước local. |
| `npx --yes markdownlint-cli2 "**/*.md"` | Chạy Markdown lint nếu Node.js/npm sẵn có. |

Các lệnh trên được chạy từ thư mục gốc repository. Không có lệnh test
ứng dụng vì repository không chứa mã ứng dụng hoặc bộ test.

## Workflow tài liệu

Workflow `.github/workflows/docs-ci.yml` được cấu hình chạy khi push lên
`main` và khi có Pull Request hướng vào `main`. Job kiểm tra Markdown và
liên kết chạy trước job deploy. Deploy chỉ được phép khi sự kiện là push
trên `main`; GitHub Pages cần được bật riêng trong repository settings.

## OpenAPI

OpenAPI không áp dụng: repository không cung cấp HTTP API. Không có
endpoint hoặc schema API để mô tả.
