# Tài Liệu Kiểm Thử Thủ Công Chi Tiết (Manual Test Guide)

- **Dự án:** Phone Mô Phỏng PWA v2 (`phone-mophong-pwa-v2`)
- **Nhánh kiểm thử:** `feat/device-detect-coloros-focus-lock`
- **Commit tính năng:** `27685d9` (baseline rollback: `939a2a6`)
- **Phiên bản Service Worker:** `phone-app-v2.10`
- **Ngày tạo:** 2026-12-20
- **Phạm vi kiểm thử:** Tự nhận diện kiểu máy & đề xuất giao diện (`OPPO → ColorOS`, `iPhone → iOS`, `Android khác → Google Phone`), giao diện OPPO ColorOS đối chiếu 3 ảnh mẫu trong `Templet/`, khóa chống xao nhãng & ẩn cửa sổ nổi, luồng gọi thật 2 máy (`index.html` ↔ `receiver.html`), kiểm tra sai số, lịch sử cuộc gọi, xuất CSV và PWA/Service Worker.

---

## 1. Chuẩn bị môi trường & thiết bị

### Thiết bị khuyến nghị
1. **Máy Bên Gọi #1 (OPPO / OnePlus / realme):**
   - Thử trên cả **Chrome Android** (có User-Agent rút gọn `Android 10; K`, kiểm tra Client Hints) và **HeyTap / ColorOS Browser** (nếu có).
2. **Máy Bên Gọi #2 (iPhone / iPad):**
   - **Safari iOS** và bản đã **Thêm vào Màn hình chính** (PWA standalone).
3. **Máy Bên Gọi #3 (Android hãng khác — tùy chọn):**
   - Samsung / Xiaomi / Redmi / vivo / Google Pixel.
4. **Máy Bên Nghe (`receiver.html`):**
   - Điện thoại phụ hoặc máy tính (Chrome/Edge/Safari), mở `receiver.html`.

### Lưu ý trước khi bắt đầu
- Chạy qua **HTTPS** (bắt buộc để xin quyền Micro, Wake Lock, Service Worker và `userAgentData`).
  - Ví dụ GitHub Pages (sau khi merge lên `main`): `https://boonnythien.github.io/phone-mophong-pwa-v2/`
  - Hoặc URL preview / localhost khi test nội bộ.
- Nếu máy từng cài bản cũ, hãy mở ứng dụng **2 lần** hoặc xóa dữ liệu trang (Clear Site Data) để đảm bảo Service Worker nâng lên `phone-app-v2.10`.
- Chuẩn bị **test sạch** (xóa `localStorage` hoặc mở tab ẩn danh) cho các case kiểm tra giá trị mặc định (`theme: 'auto'`, `focusLock: true`, `showFsFloatBtn: false`).
- Tham số URL hỗ trợ xem nhanh giao diện trên bất kỳ máy nào:
  - `?theme=coloros` — ép giao diện OPPO ColorOS
  - `?theme=ios` — ép giao diện iPhone (iOS 26 Liquid Glass)
  - `?theme=android` — ép giao diện Google Phone (Android)
  - `?theme=auto` — tự động nhận diện theo máy
  - `?room=8888` — đặt nhanh mã phòng kết nối

### Mở menu cấu hình ẩn
- Cách chính: bấm **`*#00#`** (hoặc `*#9999#`) rồi nhấn **Gọi**.
- Cách dự phòng (khi không trong cuộc gọi): nhấn giữ **góc trên bên trái màn hình** trong **4 giây** (khi `focusLock` bật) hoặc **3 giây** (khi `focusLock` tắt).

---

## 2. Danh sách kiểm thử chi tiết

Ký hiệu trạng thái: `[ ]` Chưa test · `[x] ĐẠT` · `[!] LỖI` · `[-] Bỏ qua`

### Nhóm A — Tự nhận diện kiểu máy & đề xuất giao diện

| ID | Mục kiểm thử | Điều kiện & Các bước thực hiện | Kết quả mong đợi | Trạng thái | Ghi chú |
|---|---|---|---|---|---|
| TC-01 | Mặc định tự động nhận diện (dữ liệu sạch) | Xóa dữ liệu trang trên máy mới → mở `index.html` → bấm `*#00#` + Gọi. | `Giao diện hệ điều hành` mặc định là `Tự động khớp máy (...)`. Khung nhận diện có màu xanh lá, nhãn **`Tự động khớp`**. | `[ ]` | |
| TC-02 | Nhận diện OPPO trên Chrome Android | Mở bằng Chrome Android trên máy OPPO (dữ liệu sạch). Đợi 1 giây rồi vào `*#00#`. | Giao diện ngoài tự chuyển sang **ColorOS**. Trong `*#00#` hiển thị `Máy nhận diện: OPPO (CPHxxxx)` (hoặc mã China như `PJT110`/`PEEM00`). | `[ ]` | |
| TC-03 | Nhận diện OPPO trên trình duyệt gốc (HeyTap/ColorOS) | Mở bằng HeyTap Browser / ColorOS Browser trên OPPO. | Hiển thị ngay giao diện **ColorOS** không bị chớp sang iOS. | `[ ]` | |
| TC-04 | Nhận diện OnePlus / realme (nếu có máy) | Mở bằng Chrome trên OnePlus hoặc realme. | Khung nhận diện báo đúng hãng (`OnePlus` / `realme`), đề xuất **`ColorOS (OPPO)`**, tự áp dụng ColorOS khi ở chế độ `Tự động`. | `[ ]` | |
| TC-05 | Nhận diện iPhone / iPad | Mở trên Safari iOS (hoặc PWA Màn hình chính) trên iPhone/iPad. | Tự chọn **`iOS 26 Liquid Glass`**. Trong `*#00#` hiển thị `iPhone (iOS)` hoặc `iPad (iPadOS)`, nhãn **`Tự động khớp`**. | `[ ]` | |
| TC-06 | Nhận diện Android khác (Samsung/Xiaomi/vivo/Pixel) | Mở trên Samsung/Xiaomi/vivo/Pixel (hoặc máy tính dùng DevTools Mobile Emulation). | Tự chọn **`Google Phone (Android)`**. Trường hợp trình duyệt ẩn mã dòng máy (`Android 10; K` không trả `model`), hiện ghi chú nhắc chọn thủ công ColorOS nếu đang dùng OPPO. | `[ ]` | |
| TC-07 | Cảnh báo lệch kiểu máy & nút 1 chạm | Trên OPPO, vào `*#00#` → đổi `Giao diện hệ điều hành` sang `iPhone (iOS 26 Liquid Glass)` → bấm Lưu → mở lại `*#00#` → nhấn **`Áp dụng đề xuất: ColorOS (OPPO)`** → Lưu. | Khi mở lại `*#00#`: khung nhận diện chuyển **màu vàng cam**, nhãn **`Lệch kiểu máy!`**, có cảnh báo và nút `Áp dụng đề xuất`. Sau khi bấm nút + Lưu: giao diện quay về ColorOS, ngoài màn hình mô phỏng **không** hiện popup nhắc nhở nào. | `[ ]` | |
| TC-08 | Ghi đè bằng URL query `?theme=` | Mở `index.html?theme=coloros`, sau đó `?theme=ios`, sau đó `?theme=android` trên cùng 1 máy. | Giao diện đổi đúng theo tham số URL ngay khi tải trang; tham số không hợp lệ (vd `?theme=abc`) tự fallback về `auto` mà không lỗi JS. | `[ ]` | |

---

### Nhóm B — Giao diện OPPO ColorOS (đối chiếu 3 ảnh trong `Templet/`)

| ID | Mục kiểm thử | Điều kiện & Các bước thực hiện | Kết quả mong đợi | Trạng thái | Ghi chú |
|---|---|---|---|---|---|
| TC-09 | Màn hình chính `Cuộc gọi` + bàn phím nổi | Bật ColorOS (trên OPPO hoặc `?theme=coloros`). So sánh với ảnh `photo_2026-12-20_22-43-25.jpg`. | Thanh trên có pill **`Tất cả \| Bị nhỡ`** + icon tìm kiếm/3 chấm bên phải; tiêu đề lớn **`Cuộc gọi`**; bàn phím nổi nền trắng bo góc trên + thanh nắm xám ở giữa; 12 phím không viền đúng chữ Việt (`1` có icon `oo`, `2` `AĂÂBC`, `3` `DĐEÊF`, `6` `MNOÔƠ`, `8` `TUƯV`, `*` `,`, `0` `+`, `#` `;`); nút gọi tròn xanh lá giữa; thanh đáy chỉ có **2 tab: `Cuộc gọi` và `Danh bạ`**. | `[ ]` | |
| TC-10 | Nhập số, giữ phím `0`/`⌫`, `Thêm liên hệ` | Trên bàn phím ColorOS, bấm `0988064235`, nhấn giữ `0` để ra `+`, bấm `⌫` từng ký tự rồi giữ `⌫` lâu; bấm **`Thêm liên hệ`**. | Khi chưa nhập số không hiện khung số (giống ảnh mẫu). Khi nhập số hiện dãy số đậm + link xanh **`Thêm liên hệ`**, nút `⌫` đậm lên. Giữ `0` chèn `+`; giữ `⌫` xóa toàn bộ. `Thêm liên hệ` mở sheet lưu vào Danh bạ. | `[ ]` | |
| TC-11 | Thu gọn & mở lại bàn phím nổi | Nhấn thanh kéo xám phía trên bàn phím hoặc icon lưới chấm bên trái nút Gọi → sau đó nhấn nút tròn xanh góc phải dưới. | Bàn phím ẩn xuống, lộ danh sách `Cuộc gọi` toàn màn hình và hiện nút FAB tròn xanh lá. Nhấn FAB mở lại bàn phím mượt. | `[ ]` | |
| TC-12 | Danh sách lịch sử & bộ lọc `Tất cả \| Bị nhỡ` | Tạo ít nhất 1 cuộc gọi thành công và 1 cuộc gọi thất bại/sai số. Chuyển qua lại giữa **`Tất cả`** và **`Bị nhỡ`**. | Dòng gọi đi hiển thị mũi tên `↖`, số đậm, badge nhỏ **`VoLTE`**, **`HD`**, icon ghi âm (với cuộc đã nghe) + `Việt Nam`, giờ bên phải và nút **`(i)`**. Tab **`Bị nhỡ`** chỉ lọc các cuộc nhỡ/thất bại/từ chối/không phản hồi (chữ đỏ). | `[ ]` | |
| TC-13 | Màn hình Chi tiết cuộc gọi full-screen | Nhấn nút **`(i)`** trên 1 dòng lịch sử ColorOS. So sánh với ảnh `photo_2026-12-20_22-43-31.jpg`. | Mở toàn màn hình nền xám nhạt `#f4f5f7`: mũi tên quay lại `←`, icon thêm danh bạ + 3 chấm, avatar tròn xám lớn, số đậm + `Việt Nam`, 3 thẻ trắng **`Gọi`**, **`Nhắn tin`**, **`Video`**, mục **`Nhật ký cuộc gọi`** + link xanh **`Xem tất cả`**, thẻ trắng có `DD/MM/YY HH:MM`, badge `VoLTE` `HD`, trạng thái + thời lượng, nút **`Xóa mục này`**. Bấm `Gọi` gọi lại ngay; bấm thêm danh bạ mở form điền sẵn số; bấm `Xóa mục này` xóa đúng dòng đó. | `[ ]` | |
| TC-14 | Màn hình đang gọi ColorOS (3×3 nút kính mờ) | Từ ColorOS, gọi số hợp lệ (có thể bật `Chế độ test 1 máy`). So sánh với ảnh `photo_2026-12-20_22-42-31.jpg`. | Nền gradient nâu ấm đồng đều từ sát mép trên (không hở dải trắng/xanh); trên đầu hiện `-` (nếu số chưa lưu) hoặc tên liên hệ, dòng 2 hiện `<số> Việt Nam`, dòng 3 hiện **`Đang chờ...`** rồi chuyển sang **`00:00`** khi bắt máy. Lưới 3×3: `Sẵn sàng ghi` (tròn trắng), `Giữ máy` (mờ), `Thêm cuộc gọi` (mờ), `Tắt tiếng`, `Cuộc gọi video` (mờ), `Tóm tắt` (viền cầu vồng), `Loa`, `Kết thúc` (tròn đỏ), `Bàn phím quay số`. | `[ ]` | |
| TC-15 | Thanh trạng thái ColorOS khi Toàn màn hình | Bật Toàn màn hình trên ColorOS (bằng tự động khi bấm Gọi hoặc nút trong `*#00#`). | Thanh trên hiển thị giờ bên trái, **`WiFi`**, **`VoLTE`**, cột sóng và **viên pin có số %** bên phải; không hiển thị icon app mạng xã hội gây xao nhãng. Khi đang gọi chữ/icon đổi sang màu trắng nổi rõ trên nền nâu. | `[ ]` | |
| TC-16 | Chế độ Tối & tab `Danh bạ` trên ColorOS | Chuyển `Danh bạ`, tìm kiếm liên hệ. Vào `*#00#` đổi `Chế độ Sáng / Tối` sang `Luôn nền Tối` → kiểm tra lại tất cả màn hình ColorOS. | Tab `Danh bạ` đồng bộ phong cách bo tròn ColorOS. Nền Tối có độ tương phản tốt trên cả `Cuộc gọi`, bàn phím, Chi tiết và đang gọi; không chữ đen trên nền tối. | `[ ]` | |

---

### Nhóm C — Giao diện iPhone (iOS 26 Liquid Glass) & Android (Material You)

| ID | Mục kiểm thử | Điều kiện & Các bước thực hiện | Kết quả mong đợi | Trạng thái | Ghi chú |
|---|---|---|---|---|---|
| TC-17 | Giao diện iPhone không bị hồi quy | Mở với `?theme=ios` (hoặc trên iPhone). Kiểm tra 5 tab đáy, bàn phím Liquid Glass, `Gần đây`, `(i)` chi tiết dạng bottom sheet, gọi thử. | 5 tab (`Mục ưa thích`, `Gần đây`, `Danh bạ`, `Bàn phím`, `Thư thoại`) hoạt động bình thường; không lẫn style ColorOS; màn gọi đi nền tối xanh than không hở mép trắng trên cùng. | `[ ]` | |
| TC-18 | Giao diện Android không bị hồi quy | Mở với `?theme=android`. Kiểm tra 4 tab (ẩn `Thư thoại`), bàn phím Material You, nút `Gọi` dạng viên nang xanh, gọi thử. | Hiển thị đúng Material You, avatar tròn ở màn đang gọi, thanh nút 4 icon + nút đỏ viên nang hoạt động tốt. | `[ ]` | |
| TC-19 | Chuyển đổi qua lại giữa 3 giao diện | Đang đứng ở tab `Gần đây` hoặc `Mục ưa thích` (iOS) → vào `*#00#` đổi sang `ColorOS` → Lưu → đổi lại `iOS`. | Khi vào `ColorOS` tự chuyển về tab `Cuộc gọi` (không kẹt ở tab bị ẩn). Dữ liệu lịch sử và danh bạ đồng bộ nguyên vẹn ở cả 3 giao diện. | `[ ]` | |

---

### Nhóm D — Khóa chống xao nhãng & ẩn cửa sổ nổi (Focus Lock)

| ID | Mục kiểm thử | Điều kiện & Các bước thực hiện | Kết quả mong đợi | Trạng thái | Ghi chú |
|---|---|---|---|---|---|
| TC-20 | Ẩn nút nổi `Toàn màn hình` mặc định | Dữ liệu sạch → mở `index.html` trên trình duyệt thường (không phải PWA). | **Không** có viên nút nổi `Toàn màn hình` ở góc phải trên cùng màn hình chính (tránh che icon header & lộ mô phỏng). | `[ ]` | |
| TC-21 | Bật/tắt lại nút nổi trong `*#00#` | Vào `*#00#` → tích `Hiện nút Toàn màn hình nổi trên màn hình chính` → Lưu → kiểm tra → bỏ tích lại. | Khi bật: nút hiện trở lại (trừ khi đã ở fullscreen/PWA/đang gọi). Khi tắt: ẩn hoàn toàn. | `[ ]` | |
| TC-22 | Không có popup `confirm()` / `alert()` gốc & tooltip `title` | Di chuột/nhấn giữ lâu trên thanh trạng thái, các dòng lịch sử, nút `Xóa` ở tab `Gần đây` (cả khi bật & tắt `focusLock`). | Khi `focusLock` bật: nút `Xóa` ở header `Gần đây` bị ẩn (chỉ xóa trong `*#00#`). Khi `focusLock` tắt: bấm `Xóa` mở sheet xác nhận **trong app** (`Hủy` / `Xóa tất cả`), **không** hiện hộp thoại `... says` của trình duyệt. Không xuất hiện tooltip vàng/xám `title`. | `[ ]` | |
| TC-23 | Chặn cử chỉ trình duyệt gây xao nhãng | Thử nhấn giữ khoảng trống (context menu), kéo ảnh/icon (`drag`), bôi đen chữ ngoài ô nhập, chụm 2 ngón zoom (`pinch`), `Ctrl + +/-` trên máy tính. | Bị chặn hoàn toàn khi `focusLock` bật; các ô nhập liệu trong `*#00#`, tìm kiếm danh bạ và thêm liên hệ vẫn gõ & chọn chữ bình thường. | `[ ]` | |
| TC-24 | Đóng sạch sheet nổi khi bắt đầu gọi | Mở sheet `Thêm liên hệ` hoặc `Chi tiết cuộc gọi` rồi gọi lại số (từ `Chi tiết` hoặc mô phỏng gọi nhanh). | Mọi sheet/modal nổi (`addContactSheet`, `callDetailSheet`, `cosDetailScreen`, `iosInstallSheet`, `confirmClearSheet`, `secretModal`) đóng ngay khi màn hình gọi mở lên. | `[ ]` | |
| TC-25 | Khóa tab & khóa vùng nhấn giữ góc khi đang gọi | Trong lúc màn hình gọi đang hiển thị: thử nhấn giữ góc trên trái 5 giây, thử bấm vùng thanh tab đáy. | **Không** mở menu `*#00#` và **không** đổi tab ngầm phía sau khi đang gọi. Sau khi cúp máy về rảnh, giữ góc trên trái `4 giây` mới mở lại được `*#00#`. | `[ ]` | |
| TC-26 | Thoát Toàn màn hình cần 3 chạm khi khóa bật | Vào Toàn màn hình (tự động khi bấm Gọi hoặc qua `*#00#`). Khi `focusLock` bật, chạm đúp (2 lần) lên thanh trạng thái → sau đó chạm nhanh **3 lần** trong `0.7s`. | Chạm 2 lần **không** bị thoát nhầm. Chạm 3 lần thoát sạch toàn màn hình. Khi tắt `focusLock`, 2 chạm thoát như cũ. | `[ ]` | |
| TC-27 | Không có phản ứng gây lỗi ở các nút phụ ColorOS | Trong màn `Cuộc gọi` / `Chi tiết` / đang gọi ColorOS, chạm các nút trang trí (`Nhắn tin`, `Video`, `Giữ máy`, `Thêm cuộc gọi`, `Cuộc gọi video`, `Tóm tắt`, icon tìm kiếm/3 chấm). | Không bật alert/toast giả hay chuyển trang lạ; mô phỏng giữ nguyên sự liền mạch. Nút `Sẵn sàng ghi` đổi trạng thái sáng/mờ êm ái. | `[ ]` | |

---

### Nhóm E — Luồng cuộc gọi thật 2 máy, kiểm tra sai số & âm thanh

| ID | Mục kiểm thử | Điều kiện & Các bước thực hiện | Kết quả mong đợi | Trạng thái | Ghi chú |
|---|---|---|---|---|---|
| TC-28 | Cấp quyền Micro trước khi gọi | Mở `*#00#` → bấm **`1. Cấp quyền Micro trước`** → Cho phép. | Hiện thông báo xanh thành công; lúc gọi thật không bị bật popup xin quyền Micro làm lộ web. | `[ ]` | |
| TC-29 | Gọi số hợp lệ & đàm thoại 2 chiều | Trên máy Bên Nghe mở `receiver.html`, nhập Room ID (vd `8888`), bấm **`Bắt đầu trực`**. Trên Bên Gọi dùng cùng Room ID, gọi `0912345678`. Bên Nghe bấm **`Nghe máy`**. Nói thử 2 chiều trong ~15 giây; nếu trình duyệt hiện **`Bật âm thanh`**, bấm nút đó. | Bên Nghe đổ chuông & hiện đúng `0912 345 678`. Khi nghe máy: hết tiếng tút chờ bên gọi, bộ đếm giây chạy đồng bộ cả 2 máy, nghe rõ 2 chiều; trạng thái chẩn đoán cho thấy ICE kết nối và bộ đếm audio tăng. | `[ ]` | |
| TC-30 | Tắt tiếng, Loa, Bàn phím quay số (DTMF) | Khi đang kết nối: bật/tắt **`Tắt tiếng`**, **`Loa`**, mở **`Bàn phím quay số`** bấm `123#`, rồi bấm **`Ẩn`**. | `Tắt tiếng` ngắt mic phía gửi. `Loa` đổi âm lượng. Phím DTMF phát âm + hiển thị trên dòng `dtmfLog` của Bên Nghe. Bấm `Ẩn` quay về đúng lưới 3×3 của ColorOS (hoặc iOS/Android tương ứng). | `[ ]` | |
| TC-31 | Kết thúc cuộc gọi từ 2 phía | Lần 1: Bên Gọi bấm `Kết thúc`. Lần 2: Bên Nghe bấm **`Cúp máy`**. | Cả 2 máy kết thúc mượt, ghi đúng trạng thái **`Đã nghe`** kèm đúng thời lượng thực tế (tính theo đồng hồ thực), tự tắt Wake Lock nếu không ở fullscreen. | `[ ]` | |
| TC-32 | Từ chối / Hủy trước khi nghe / Không phản hồi | (a) Bên Nghe bấm **`Từ chối`**; (b) Bên Gọi cúp khi đang đổ chuông; (c) Để chuông > 32s không ai nghe. | (a) Báo `Người dùng bận` (ColorOS) / `người dùng bận` (iOS) + phát âm bận, log đỏ `Người dùng bận`; (b) log `Đã hủy`, chuông Bên Nghe ngắt ngay; (c) tự ngắt sau ~32s báo `Không có phản hồi`. | `[ ]` | |
| TC-33 | Kiểm tra sai số (luật chuẩn VN) | Thử gọi `0123456789` (sai đầu mạng), `09123` (thiếu số), `09123456789` (thừa số). | Chờ ~1.3s rồi phát **âm SIT 3 nốt lỗi tổng đài** (2 chu kỳ) và ngắt báo `Không thể kết nối` (ColorOS/Android) hoặc `cuộc gọi thất bại` (iOS). **Máy Bên Nghe KHÔNG đổ chuông**, chỉ ghi nhận âm thầm trong lịch sử là sai số. | `[ ]` | |
| TC-34 | File ghi âm báo sai số tùy chỉnh | Vào `*#00#` → `Nạp file ghi âm báo sai số` (chọn file `.mp3`/`.m4a`/`.wav` < 3MB) → Lưu → gọi sai số. Sau đó thử `Xóa file`. | Tự chuyển chế độ phát file ghi âm, phát đúng file khi bấm sai số; F5 vẫn giữ file (IndexedDB). Khi xóa file tự quay về `sit_tone`. | `[ ]` | |
| TC-35 | Chế độ test 1 máy (`demoMode`) | Bật `Chế độ test 1 máy (tự bắt máy sau 4s)` trong `*#00#` → Lưu → gọi `0988064235`. (Test xong nhớ tắt lại.) | Tự đổ chuông ~4.2s rồi tự chuyển sang `00:00` đếm giờ mà không cần mở máy Bên Nghe. | `[ ]` | |

---

### Nhóm F — Bảo mật hiển thị, Lịch sử, Xuất CSV & PWA

| ID | Mục kiểm thử | Điều kiện & Các bước thực hiện | Kết quả mong đợi | Trạng thái | Ghi chú |
|---|---|---|---|---|---|
| TC-36 | Chống XSS ở Danh bạ & Lịch sử | Thêm liên hệ số `0999888777` với tên `<img src=x onerror=alert(1)>` → gọi thử → xem tab `Danh bạ`, `Cuộc gọi`/`Gần đây`, màn `Chi tiết`, và log Bên Nghe. | Hiển thị nguyên văn chuỗi ký tự, **không** bật `alert(1)` hay vỡ layout ở bất kỳ màn hình nào. | `[ ]` | |
| TC-37 | Lưu lịch sử sau F5 & đóng trang giữa cuộc gọi | Đang gọi dở hoặc đã gọi xong, đóng/tải lại trang (`pagehide`) → mở lại ứng dụng và `receiver.html`. | Cả lịch sử Bên Gọi và Bên Nghe đều giữ nguyên qua `localStorage`, không mất bản ghi cuộc gọi đang diễn ra, không trùng bản ghi. | `[ ]` | |
| TC-38 | Xuất CSV trên Bên Nghe | Trên `receiver.html`, bấm **`Xuất CSV`** → mở bằng Excel / Google Sheets (nếu có số/tên bắt đầu bằng `=`, `+`, `-`, `@`). | File CSV có BOM UTF-8, hiển thị đúng dấu tiếng Việt; ký tự nguy hiểm được vô hiệu hóa tiền tố `'` tránh thực thi công thức Excel. | `[ ]` | |
| TC-39 | Service Worker `phone-app-v2.10` & mở lại khi rớt mạng | Mở DevTools → Application → Service Workers → kiểm tra cache `phone-app-v2.10` có đủ 7 asset; bật Offline và tải lại trang. | Ứng dụng vẫn tải được giao diện cơ bản từ cache `phone-app-v2.10`, không còn giữ cache bản cũ. | `[ ]` | |
| TC-40 | Bố cục màn hình nhỏ & độ mượt | Test khung `360×667` và `390×844` (và xoay/mở bàn phím hệ thống trong `*#00#`). Kiểm tra Console. | Không tràn ngang, không đè nút Gọi / tab bar, các hàng lịch sử ColorOS phía trên vẫn cuộn mượt; **0 lỗi đỏ** trong Console. | `[ ]` | |

---

## 3. Mẫu ghi nhận lỗi (Bug Report)

Khi phát hiện case `[!] LỖI`, ghi lại theo mẫu sau để dễ sửa nhanh:

```text
- ID test case: TC-__
- Thiết bị & OS: (vd: OPPO Reno12 / ColorOS 15, iPhone 15 / iOS 18.5)
- Trình duyệt & chế độ: (Chrome / Safari / HeyTap / PWA Màn hình chính)
- Chế độ giao diện: (auto / coloros / ios / android)
- Các bước tái hiện:
  1. ...
  2. ...
- Kết quả thực tế:
- Kết quả mong đợi:
- Ảnh chụp màn hình / lỗi Console (nếu có):
```

---

## 4. Tổng hợp ký duyệt kết quả kiểm thử

| Nhóm kiểm thử | Tổng số case | Đạt | Lỗi | Bỏ qua |
|---|---:|---:|---:|---:|
| A. Tự nhận diện kiểu máy & đề xuất | 8 | | | |
| B. Giao diện OPPO ColorOS (`Templet/`) | 8 | | | |
| C. Giao diện iOS & Android | 3 | | | |
| D. Khóa chống xao nhãng & ẩn cửa sổ nổi | 8 | | | |
| E. Luồng gọi 2 máy, sai số & âm thanh | 8 | | | |
| F. Bảo mật, lịch sử, CSV & PWA | 5 | | | |
| **Tổng cộng** | **40** | | | |

- **Người kiểm thử:** ______________________
- **Ngày hoàn tất:** ______________________
- **Kết luận:** `[ ]` Sẵn sàng merge `main` & triển khai GitHub Pages · `[ ]` Cần sửa lỗi trước khi merge

---

## 5. Rollback nhanh nếu cần
- Quay về bản ổn định trước nhánh này: `git reset --hard 939a2a6`
- Hoặc chỉ hoàn tác commit tính năng: `git revert 27685d9`
