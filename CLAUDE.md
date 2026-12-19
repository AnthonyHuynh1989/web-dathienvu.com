# CLAUDE.md

File này Claude Code đọc mỗi khi làm việc trong repo. Trả lời bằng tiếng Việt.

## Luật giao diện trước (bắt buộc, Giám đốc duyệt 19/12/2026)
Bài học 19/12/2026 (Hanson Clean, PR 870): app code xong chạy đúng chức năng, test xanh, nhưng nhìn không giống bản mẫu đã duyệt vì AI chỉ sửa nội dung màn cũ, không dựng lại phần nhìn và không so trước khi mở Pull Request.
1. **Mọi tính năng phải có giao diện HTML trước.** Một file HTML thường `specs/<tính năng>/giao-dien.html` (mobile 390 px trước, thêm máy tính nếu có màn máy tính), đăng thành link xem trên điện thoại. Chưa có giao diện được người duyệt OK thì không viết plan, không code. Tính năng không có màn hình (job nền, API) ghi "Không có giao diện" trong spec.
2. **Chỉ thiết kế cho tới khi người duyệt bảo code.** Sửa giao diện thì sửa đúng chỗ trong file HTML, không vẽ lại cả trang (đỡ tốn token).
3. **Code phải giống giao diện đã duyệt.** Dựng lại phần nhìn theo file HTML (khung, khối, chữ, màu, nút), không chỉ đổi nội dung trên màn cũ. File HTML là chuẩn để so.
4. **So trước khi mở Pull Request.** Chụp từng màn thật (390 px, và máy tính nếu có) đặt cạnh giao diện HTML, gửi người duyệt. Người duyệt OK mới mở Pull Request; ảnh so sánh đính kèm Pull Request. Test xanh không thay cho bước này.
