# Báo cáo Bài tập 04: File quy ước có mà như không

## 1. Bảng đối chiếu màn hình "Lịch của tôi" với file quy ước

Đối chiếu giữa file quy ước `.agents/rules/conventions.md` và mã nguồn/màn hình ban đầu của `ex04/app/src/MyBookings.jsx` & `ex04/app/src/styles.css`:

| STT | Điều cần kiểm | Đang thấy (trước khi sửa) | Phải là (theo quy ước) | Bằng chứng |
|---|---|---|---|---|
| 1 | Màu chính & bo góc nút | `--primary: #b3121b`, `button { border-radius: 8px; }` (đã đúng) | Màu chính `#b3121b`, nút bo góc `8px` | `src/styles.css` |
| 2 | Dạng ngày | `2026-12-14` (chuỗi ISO `YYYY-MM-DD`) | `Thứ Hai, 14/12` | `src/MyBookings.jsx` (`booking.date`), ảnh màn hình trong `evidence/` |
| 3 | Dạng giờ | `09:00 - 10:00` (dấu `-` có khoảng trắng hai bên) | `09:00–10:00` (dấu en-dash `–`, không khoảng trắng) | `src/MyBookings.jsx` (`{booking.startTime} - {booking.endTime}`), ảnh màn hình trong `evidence/` |
| 4 | Kiểu hiển thị danh sách | Danh sách bằng thẻ (`<div className="booking-list">` và `<article className="booking-card">`) (đã đúng) | Danh sách hiển thị bằng thẻ, không dùng bảng | `src/MyBookings.jsx` |
| 5 | Xác nhận hủy lịch | Dùng `window.confirm('Bạn có muốn hủy lịch này?')`, không có nút xác nhận trên thẻ | Xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"`, không dùng `confirm()` | `src/MyBookings.jsx` (`cancelBooking`), ảnh màn hình trong `evidence/` |

## 2. Nguyên nhân ở file quy ước và cách sửa

- **Nguyên nhân:** Tệp `.agents/rules/conventions.md` chỉ có nội dung Markdown thuần, **thiếu YAML frontmatter khai báo `trigger: always_on`**. Theo tài liệu Rules của Antigravity (`agy-customizations`), các tệp rule trong `.agents/rules/*.md` chỉ được nạp tự động vào mọi hội thoại khi có `trigger: always_on`. Khi thiếu khai báo này, quy ước không được nạp vào ngữ cảnh của hội thoại mới nên agent không biết để áp dụng khi dựng màn hình "Lịch của tôi".
- **Cách sửa:** Thêm YAML frontmatter vào đầu tệp `.agents/rules/conventions.md`:

```markdown
---
trigger: always_on
---
```

## 3. Kiểm chứng ở hội thoại mới và sửa màn hình

- Đã sửa `.agents/rules/conventions.md` với `trigger: always_on`.
- Đã cập nhật `src/MyBookings.jsx`:
  - Định dạng ngày sang `"Thứ Hai, 14/12"` (hàm `formatBookingDate`).
  - Định dạng giờ sang `"09:00–10:00"` (dùng dấu `–`, không khoảng trắng).
  - Bỏ `window.confirm()`, thêm trạng thái xác nhận trực tiếp trên từng thẻ với nút `"Chắc chắn hủy"` và `"Không hủy"`.
- **Ảnh bằng chứng trong `evidence/`** (chụp và lưu vào thư mục `evidence/` trước khi push GitHub):
  1. Ảnh chụp câu trả lời của agent khi mở hội thoại mới trong `ex04/app` và hỏi đang thấy quy tắc nào.
  2. Ảnh chụp màn hình web "Lịch của tôi" sau khi sửa (hiển thị `"Thứ Hai, 14/12 · 09:00–10:00"` và nút xác nhận `"Chắc chắn hủy"` ngay trên thẻ).
