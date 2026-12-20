# Web App Mô Phỏng Cuộc Gọi 1 Đầu Dây (PWA — Bản v2)

## Điểm mới ở bản v2
1. **Tự kiểm tra sai số chuẩn Việt Nam:**
   - Số hợp lệ (di động 10 số đầu `03/05/07/08/09`, máy bàn `02x` 11 số, tổng đài `1800/1900`, số khẩn cấp `113/114/115` hoặc số đã lưu trong Danh bạ) mới đổ chuông về máy **Bên Nghe**.
   - Nếu bấm thiếu/thừa số hoặc sai đầu mạng: máy **Bên Gọi** tự chờ ~1,3 giây rồi phát **âm báo lỗi tổng đài chuẩn ITU (SIT tone)** (hoặc phát **file ghi âm tổng đài thật** mà bạn tự nạp vào trong `*#00#`) rồi tự ngắt báo `cuộc gọi thất bại` / `Không thể kết nối`. Máy **Bên Nghe** không bị đổ chuông mà chỉ ghi nhận âm thầm trong mục lịch sử.
2. **Tự khớp chế độ Sáng / Tối (Auto Dark Mode):** Tự chuyển giao diện sáng hoặc tối theo cài đặt hệ thống của iPhone / Android để không bị lệch tông.
3. **Nút "Thêm số" hoạt động thật + khóa thao tác web:** Chặn zoom, chặn chọn chữ, chặn menu giữ lâu trên trình duyệt.

## Cách cài nhanh
1. Giải nén ZIP và tải thư mục lên host tĩnh có HTTPS (ví dụ `app.netlify.com/drop` hoặc GitHub Pages).
2. Mở link `index.html` trên máy **Bên Gọi** -> **Thêm vào Màn hình chính** (icon xanh lá tên `Điện thoại`).
3. Mở app từ màn hình chính -> bấm **`*#00#`** + nhấn **Gọi** để:
   - Đặt **Mã phòng** khớp với máy Bên Nghe (`receiver.html`).
   - Chọn **Luật kiểm tra sai số** và (nếu muốn giống 100%) bấm **Nạp file ghi âm báo sai số** (file `.mp3`/`.m4a` ghi âm câu *"Số máy quý khách vừa gọi không đúng..."* từ nhà mạng thật).
   - Bấm **1. Cấp quyền Micro trước** để tránh bật popup trình duyệt lúc gọi.
