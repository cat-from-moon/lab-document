# Tạo website tài liệu local

Tutorial này hướng dẫn người mới thiết lập và xem website tài liệu của
repository từ đầu đến cuối.

## Trước khi bắt đầu

Cần có Git và Python 3.10 trở lên. Không cần cài package ứng dụng vì
repository này chỉ chứa tài liệu.

## Các bước

1. Clone repository và chuyển vào thư mục:

   ```bash
   git clone https://github.com/cat-from-moon/lab-document.git
   cd lab-document
   ```

2. Tạo và kích hoạt môi trường ảo Python.

   Trên Windows PowerShell:

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   Trên Linux hoặc macOS:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

3. Cài Material for MkDocs:

   ```bash
   python -m pip install mkdocs-material
   ```

4. Build site và khởi động máy chủ xem trước:

   ```bash
   mkdocs build --strict
   mkdocs serve
   ```

5. Mở `http://127.0.0.1:8000/lab-document/` trong trình duyệt.

## Kết quả mong đợi

Trang chủ hiện bốn miền Tutorials, How-To Guides, Technical Reference và
Explanation. Các liên kết điều hướng mở được các trang tương ứng và lệnh
build hoàn tất mà không có cảnh báo MkDocs.

Để dừng máy chủ local, nhấn `Ctrl+C` trong terminal. Nếu PowerShell chặn
kích hoạt môi trường ảo, có thể chạy lệnh `mkdocs` sau khi cài package vào
môi trường Python đã chọn mà không kích hoạt script.
