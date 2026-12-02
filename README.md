# Thực hành GitHub: Hello World

Bài thực hành này hướng dẫn quy trình cơ bản trên GitHub: tạo kho chứa, làm việc
trên một nhánh riêng, lưu thay đổi bằng commit và đề xuất gộp thay đổi qua pull
request.

## Bốn khái niệm cốt lõi

- **Repository (kho chứa):** Nơi lưu trữ các tệp của dự án cùng lịch sử thay đổi.
- **Branch (nhánh):** Một dòng phát triển riêng, giúp bạn chỉnh sửa mà không ảnh
  hưởng ngay đến nhánh chính.
- **Commit:** Một lần lưu các thay đổi vào lịch sử của nhánh, thường kèm lời mô
  tả ngắn về nội dung đã sửa.
- **Pull request (PR):** Đề xuất đưa các thay đổi từ nhánh này vào nhánh khác;
  mọi người có thể xem xét trước khi gộp.

## Thực hành

1. **Tạo repository:** Trên GitHub, tạo repository mới tên `hello-world`. Chọn
   khởi tạo bằng README để có tệp đầu tiên.
2. **Tạo branch:** Mở danh sách nhánh, tạo nhánh `readme-edits` từ nhánh chính
   (`main`).
3. **Sửa và commit:** Trong nhánh `readme-edits`, mở `README.md`, thêm một câu
   giới thiệu bản thân hoặc dự án, rồi commit thay đổi với lời nhắn như
   `Add introduction`.
4. **Mở pull request:** Tạo PR với nhánh đích là `main` và nhánh nguồn là
   `readme-edits`. Kiểm tra phần thay đổi để xác nhận nội dung cần gộp.
5. **Gộp thay đổi:** Gộp PR vào `main` sau khi xem xét. Thay đổi hiện có trong
   nhánh chính; nhánh riêng có thể được xóa sau đó.

Sau khi hoàn thành, bạn đã trải nghiệm cách repository chứa dự án, branch cô lập
công việc, commit ghi lại lịch sử và pull request giúp xem xét rồi gộp thay đổi.
