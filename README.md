# Web App Mô Phỏng Cuộc Gọi 1 Đầu Dây (PWA — Bản v2)

## Địa chỉ web

- Ứng dụng: https://boonnythien.github.io/phone-mophong-pwa-v2/
- Trang Bên Nghe: https://boonnythien.github.io/phone-mophong-pwa-v2/receiver.html
- Chọn phiên bản test (so sánh bản cũ **không cần Git**): https://boonnythien.github.io/phone-mophong-pwa-v2/legacy/
- Hướng dẫn test lỗi âm thanh 2 chiều & ma trận A/B test: [AUDIO_TEST_AND_VERSIONS.md](./AUDIO_TEST_AND_VERSIONS.md)

## Hướng dẫn sử dụng

### Máy Bên Gọi
1. Mở địa chỉ ứng dụng trên điện thoại và thêm ứng dụng vào màn hình chính.
2. Nhấn `*#00#`, sau đó nhấn **Gọi** để mở cấu hình.
3. Nhập cùng **Mã phòng** với máy Bên Nghe, ví dụ `8888`.
4. Chọn luật kiểm tra số và nạp file ghi âm báo sai số nếu cần.
5. Nhấn **Cấp quyền Micro trước** để duyệt quyền ghi âm.
6. Đóng cấu hình, nhập số rồi nhấn **Gọi**.

### Máy Bên Nghe
1. Mở địa chỉ trang Bên Nghe trên điện thoại khác hoặc máy tính.
2. Nhập đúng Mã phòng đã đặt ở máy Bên Gọi, ví dụ `8888`.
3. Nhấn **Bắt đầu trực** và giữ trang đang mở.
4. Cho phép trình duyệt dùng loa và micro nếu được hỏi.
5. Khi nghe máy, nếu trình duyệt chặn phát tiếng, nhấn **Bật âm thanh**. Nếu ICE báo thất bại trên mạng di động, nhập cấu hình TURN riêng ở cả hai máy rồi kết nối lại.

Hai máy phải dùng cùng Mã phòng để kết nối. Nếu thấy thông báo mã phòng đang được máy khác dùng, hãy đổi sang mã mới rồi cấu hình lại ở cả hai máy.

## Cài đặt PWA

- Android/Chrome: mở trang, nhấn menu trình duyệt rồi chọn **Thêm vào màn hình chính**.
- iPhone/Safari: nhấn nút chia sẻ rồi chọn **Thêm vào Màn hình chính**.
- GitHub Pages tự động cập nhật sau khi mã mới được gộp vào nhánh `main`.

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
