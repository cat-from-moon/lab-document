# 🚀 lab-document: Tài liệu Diátaxis và Docs-as-Code

[![CI Status][ci-badge]][ci-workflow]
[![License][license-badge]](LICENSE)

Tài liệu học tập về cách tổ chức và tự động hóa tài liệu nguồn mở theo
Diátaxis và Docs-as-Code. Repository hiện không chứa ứng dụng, thư viện
hay API; nội dung được xây dựng từ đề bài thực hành.

## Description / Mô tả

Repository hướng dẫn người học phân loại nội dung theo bốn miền Diátaxis,
quản lý tài liệu cùng mã nguồn và kiểm tra tài liệu bằng CI. Trang tài liệu
được xây dựng bằng MkDocs với Material for MkDocs.

## QuickStart / Minimal Working Example

Yêu cầu Python 3.10 trở lên và Git. Từ thư mục repository, chạy:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install mkdocs-material
mkdocs serve
```

Mở địa chỉ local mà MkDocs in ra (mặc định
`http://127.0.0.1:8000/lab-document/`) để xem trang chủ và điều hướng tài liệu.

## Installation

Đây là repository tài liệu, không phải package có thể cài bằng pip. Clone
repository rồi cài `mkdocs-material` như hướng dẫn Quickstart để xem hoặc
xây dựng website tài liệu.

## Documentation Link

Xem [trang tài liệu trong repository](docs/index.md). Website đã deploy lên
nhánh `gh-pages`, nhưng GitHub Pages chưa được bật nên chưa xuất bản. URL dự
kiến sau khi maintainer bật Pages:
`https://cat-from-moon.github.io/lab-document/`.

## License & Contributing

Repository được phát hành theo [MIT License](LICENSE). Xem
[CONTRIBUTING.md](CONTRIBUTING.md) để biết cách đề xuất thay đổi.

[ci-badge]: https://github.com/cat-from-moon/lab-document/actions/workflows/docs-ci.yml/badge.svg?branch=main
[ci-workflow]: https://github.com/cat-from-moon/lab-document/actions/workflows/docs-ci.yml
[license-badge]: https://img.shields.io/github/license/cat-from-moon/lab-document
