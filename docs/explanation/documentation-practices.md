# Tình huống thực hành về tài liệu

Trang này ghi lại hai tình huống trong bài lab: chọn đúng miền Diátaxis và
ngăn tài liệu lỗi thời khi code thay đổi.

## Phân loại theo Diátaxis

| Yêu cầu | Miền | Lý do |
| --- | --- | --- |
| Hướng dẫn từng bước để người mới tạo ứng dụng đầu tiên trong 10 phút. | Tutorials | Dẫn người học qua một hành trình có cấu trúc đến kết quả thực hành đầu tiên. |
| Tra cứu tên tham số, kiểu dữ liệu input/output và exceptions của `process_data()`. | Technical Reference | Đây là thông tin mô tả interface cần tra cứu chính xác. |
| Giải thích vì sao chọn Async I/O thay vì Multiprocessing cùng ưu, nhược điểm. | Explanation | Trình bày bối cảnh, lý do thiết kế và trade-off. |
| Cấu hình thư viện chạy sau HTTPS proxy trong doanh nghiệp. | How-To Guides | Giải quyết một tác vụ cụ thể trong môi trường triển khai. |

Tên hàm và công nghệ trong các yêu cầu này là tình huống bài tập, không
phải API hoặc quyết định thiết kế của repository `lab-document`.

## Xử lý tài liệu lỗi thời trong Pull Request

Kịch bản bài lab thay đổi yêu cầu Python từ 3.8 lên 3.12 và đổi tham số
`df_input` thành `data_frame`, nhưng quên cập nhật ví dụ trong README và
tutorial. Reviewer không nên approve thay đổi khi code và hướng dẫn mâu
thuẫn.

Quy trình xử lý:

1. Yêu cầu contributor cập nhật README, tutorial, API reference, ví dụ và
   những nơi khác có nhắc đến tên tham số cũ.
2. Tìm toàn bộ repository để phát hiện tham chiếu còn sót:

   ```bash
   git grep -n "df_input"
   ```

3. Chạy test và kiểm tra ví dụ tài liệu; tự động hóa ví dụ thành doctest
   hoặc test khi dự án thực tế hỗ trợ.
4. Kiểm tra runtime requirement, dependency và CI matrix để chúng thống
   nhất với phiên bản Python được hỗ trợ.
5. Đối chiếu code, public API, README, tutorials, reference và OpenAPI
   (nếu dự án có HTTP API).
6. Chạy Markdown lint, link checker, test phù hợp và
   `mkdocs build --strict`.
7. Chỉ merge sau khi review hoàn tất và CI xanh.

### Definition of Done

- [ ] Code và tài liệu cùng dùng tên tham số `data_frame`.
- [ ] Không còn hướng dẫn Python 3.8 nếu dự án đã ngừng hỗ trợ phiên bản này.
- [ ] README MWE và tutorial chạy được từ đầu đến cuối.
- [ ] API reference và OpenAPI, nếu có, khớp implementation.
- [ ] Automated tests pass.
- [ ] Markdown lint pass.
- [ ] Link checker không còn lỗi chưa xử lý.
- [ ] `mkdocs build --strict` pass.
- [ ] Pull Request được review và changelog được cập nhật khi phù hợp.
- [ ] CI xanh trước khi merge.
