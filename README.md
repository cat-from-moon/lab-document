# lab-document

Tài liệu học tập về cách tổ chức và tự động hóa tài liệu nguồn mở theo
Diátaxis và Docs-as-Code. Repository hiện không chứa ứng dụng, thư viện
hay API; nội dung được xây dựng từ đề bài thực hành.

## Mô tả

Repository hướng dẫn người học phân loại nội dung theo bốn miền Diátaxis,
quản lý tài liệu cùng mã nguồn và kiểm tra tài liệu bằng CI. Trang tài liệu
được xây dựng bằng MkDocs với Material for MkDocs.

## Quickstart

Yêu cầu Python 3.10 trở lên và Git. Từ thư mục repository, chạy:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install mkdocs-material
mkdocs serve
```

Mở địa chỉ local mà MkDocs in ra (mặc định
`http://127.0.0.1:8000/lab-document/`) để xem trang chủ và điều hướng tài liệu.

## Cài đặt

Đây là repository tài liệu, không phải package có thể cài bằng pip. Clone
repository rồi cài `mkdocs-material` như hướng dẫn Quickstart để xem hoặc
xây dựng website tài liệu.

## Tài liệu

Website GitHub Pages chưa được cấu hình hoặc xuất bản. Trong lúc chờ bật
Pages, hãy xem trước tài liệu bằng `mkdocs serve` theo hướng dẫn
[Quickstart](#quickstart).

## Giấy phép và đóng góp

Repository hiện chưa có tệp LICENSE hoặc thông tin giấy phép được xác nhận.
Không suy đoán giấy phép; maintainer cần chọn và bổ sung giấy phép trước khi
công bố điều khoản sử dụng. Xem [CONTRIBUTING.md](CONTRIBUTING.md) để biết
cách đề xuất thay đổi.
