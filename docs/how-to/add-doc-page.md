# Thêm một trang tài liệu

Hướng dẫn này dành cho contributor đã có thể build website và muốn thêm
một trang mới mà không làm hỏng điều hướng.

## Trước khi bắt đầu

Đảm bảo môi trường được thiết lập theo
[tutorial tạo website local](../tutorials/getting-started.md). Chọn miền
phù hợp với nhu cầu người đọc:

- Tutorial dẫn người mới qua một hành trình học tập.
- How-To giải quyết một tác vụ cụ thể.
- Reference ghi thông tin tra cứu chính xác.
- Explanation trình bày bối cảnh hoặc lý do thiết kế.

## Các bước

1. Tạo file Markdown trong thư mục của miền đã chọn, ví dụ
   `docs/how-to/my-task.md`.
2. Viết tiêu đề cấp một và nội dung tập trung vào đúng mục tiêu của miền.
   Dùng ví dụ kiểm chứng được; không mô tả API hoặc tính năng không có
   trong repository.
3. Thêm trang vào nhóm tương ứng trong mục `nav` của `mkdocs.yml`.
4. Build và xem trước thay đổi:

   ```bash
   mkdocs build --strict
   mkdocs serve
   ```

5. Mở trang mới qua navigation, kiểm tra các liên kết, rồi chạy
   Markdown lint cục bộ nếu có Node.js:

   ```bash
   npx --yes markdownlint-cli2 "**/*.md"
   ```

6. Gửi Pull Request. GitHub Actions sẽ chạy kiểm tra Markdown và liên kết;
   deploy chỉ diễn ra sau khi thay đổi được push lên `main`.

## Xác minh

Lệnh `mkdocs build --strict` phải thành công và trang mới phải xuất hiện
trong navigation. Nếu build báo không tìm thấy file, kiểm tra lại đường
dẫn tương đối trong `mkdocs.yml` và cách viết hoa/thường tên file.
