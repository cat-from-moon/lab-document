# Vì sao dùng Diátaxis và Docs-as-Code?

Repository này chuyển bài lab về tài liệu OSS thành một website có thể
được đọc, review và kiểm tra cùng với repository. Hai thực hành giải quyết
hai vấn đề khác nhau: Diátaxis giúp chọn hình thức nội dung; Docs-as-Code
đưa tài liệu vào quy trình phát triển.

## Bốn nhu cầu của người đọc

Diátaxis phân chia tài liệu theo nhu cầu, thay vì gom mọi thông tin vào
một trang:

- **Tutorials** giúp người mới học bằng cách hoàn thành một hành trình có
  hướng dẫn.
- **How-To Guides** giúp người đã có kiến thức giải quyết một vấn đề cụ thể.
- **Technical Reference** cung cấp thông tin chính xác để tra cứu.
- **Explanation** trình bày bối cảnh, lý do và trade-off.

Việc tách các miền giúp người đọc chọn đường đi phù hợp. Đổi lại, maintainer
cần phân loại nội dung và giữ navigation rõ ràng; một trang không nên vừa
là bài nhập môn, vừa là danh sách API, vừa là bài giải thích dài.

## Tài liệu như mã nguồn

Lưu Markdown và cấu hình MkDocs trong Git cho phép đề xuất thay đổi bằng
Pull Request, review diff và giữ lịch sử. Workflow có thể kiểm tra cú pháp
Markdown, liên kết và build site trước khi deploy.

Đổi lại, CI cần được bảo trì: link bên ngoài có thể gián đoạn, action và
dependency có thể thay đổi, còn cấu hình Pages cần quyền ghi thích hợp.
Vì vậy workflow chỉ cấp quyền `contents: write` cho job deploy; job kiểm
tra chỉ cần quyền đọc.

## Phạm vi đã xác minh

Repository hiện là một tài liệu lab, không có source code ứng dụng, API,
release hoặc giấy phép được xác nhận. Vì vậy nội dung này mô tả cấu trúc
tài liệu và quy trình đã cấu hình, không khẳng định hành vi của một sản
phẩm phần mềm. GitHub Pages cũng chưa được bật, nên website chưa được xem
là đã xuất bản.

Để xem các tình huống phân loại và bảo trì tài liệu, xem
[Documentation practices](documentation-practices.md).
