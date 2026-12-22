# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đối chiếu màn hình "Lịch của tôi" với `.agents/rules/conventions.md`, tìm nguyên nhân file quy ước không được áp dụng, sửa file quy ước và sửa màn hình cho đúng quy ước, chuẩn bị `answers.md` và `ai-log.md`. | Agent đọc tài liệu Rules (`agy-customizations`), phát hiện `.agents/rules/conventions.md` thiếu YAML frontmatter `trigger: always_on`, đối chiếu 5 mục quy ước với `src/MyBookings.jsx` và `src/styles.css`, sửa `conventions.md` và `src/MyBookings.jsx`, chạy `npm run build` thành công. | Đọc lại `conventions.md`, `src/MyBookings.jsx`, chạy `npm run build` và kiểm tra API `/api/bookings?owner=Nam`; mở trình duyệt tại `http://localhost:5190` kiểm tra giao diện thực tế. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch / thiếu gì:** Khi chạy công cụ trình duyệt tự động để chụp ảnh màn hình web, Chrome chưa bật Remote Debugging (`chrome://inspect/#remote-debugging`) nên agent chưa tự chụp được ảnh màn hình lưu vào `evidence/`. Ngoài ra, bước mở hội thoại mới trực tiếp trên IDE để hỏi agent đang thấy quy tắc nào cần người dùng thực hiện trên giao diện Antigravity IDE.
- **Phát hiện bằng cách nào:** Agent thông báo lỗi kết nối Chrome DevTools (`Could not find DevToolsActivePort`) và hướng dẫn kiểm tra `evidence/`.
- **Đã xử lý và kiểm lại ra sao:** Agent đã tạo sẵn thư mục `evidence/`, chạy `npm run server` và `npm run dev` ở `http://localhost:5190`, kiểm tra `npm run build` và API trả về đúng dữ liệu để người dùng mở trình duyệt chụp ảnh hoàn tất nộp bài.
