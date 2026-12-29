# Hướng dẫn test lỗi âm thanh 2 chiều & so sánh phiên bản (không cần Git)

Tài liệu này giúp bạn:
1. Mở và test trực tiếp **cả bản mới lẫn các bản cũ** bằng link web (không cần cài hay gõ lệnh Git).
2. Chạy **ma trận A/B test** để biết chính xác lỗi nằm ở **Bên Gọi**, **Bên Nghe**, hay **mạng**.
3. Đọc chẩn đoán `#rtcDiag` / Console và xử lý nhanh từng lỗi âm thanh 2 chiều thường gặp.

---

## 1. Link mở từng phiên bản (không cần Git)

### Cách A — Test trực tiếp trên GitHub Pages (khuyến nghị, có HTTPS sẵn cho điện thoại)

- **Trang chọn nhanh phiên bản:** `https://boonnythien.github.io/phone-mophong-pwa-v2/legacy/`

| Phiên bản | Commit gốc | Bên Gọi | Bên Nghe | Ghi chú |
|---|---|---|---|---|
| **`v2.10` (mới nhất)** | Nhánh `main` (`phone-app-v2.10`) | `https://boonnythien.github.io/phone-mophong-pwa-v2/` | `https://boonnythien.github.io/phone-mophong-pwa-v2/receiver.html` | Đã gỡ OpenRelay ngưng hoạt động, gỡ `SILENT_WAV_URI`/`pause()`, khôi phục `call.answer()` đồng bộ, giữ `#rtcDiag` + **`Bật âm thanh`** + ô TURN riêng |
| **`v2.7` (trước PR #3)** | `154907f` | `https://boonnythien.github.io/phone-mophong-pwa-v2/legacy/v2.7/` | `https://boonnythien.github.io/phone-mophong-pwa-v2/legacy/v2.7/receiver.html` | UI ColorOS 15 + WebRTC nguyên bản trước PR #3 (không có `#rtcDiag`) |
| **`v1` (bản đầu tiên)** | `f9da7f6` | `https://boonnythien.github.io/phone-mophong-pwa-v2/legacy/v1/` | `https://boonnythien.github.io/phone-mophong-pwa-v2/legacy/v1/receiver.html` | Bản gốc đầu tiên nguyên vẹn 100%, chuẩn đối chiếu |

> **Lưu ý về cache & Service Worker:**
> - Các bản trong `legacy/` **không có `sw.js` riêng** nên không ghi đè cache `phone-app-v2.10` của bản chính.
> - Để chắc chắn bản chính đang chạy `phone-app-v2.10`, mở app **2 lần** hoặc vào cài đặt trình duyệt xóa dữ liệu trang (Clear Site Data) / mở bằng **tab ẩn danh**.
> - `localStorage` được dùng chung theo tên miền: **Mã phòng** (`8888`) và **Danh bạ** tự đồng bộ giữa `v1`, `v2.7`, `v2.10`.
> - Trong `v1` và `v2.7`, icon/manifest dùng đường dẫn tương đối nên có thể báo 404 icon nhỏ trong Console — điều đó **không ảnh hưởng** đến gọi & âm thanh.

### Cách B — Test cục bộ (local) không cần Git

Nếu đã có sẵn thư mục dự án trên máy tính (hoặc tải ZIP từ GitHub):
```bash
python3 -m http.server 8000
```
Sau đó mở trên cùng máy tính (trình duyệt cho phép Micro trên `localhost` mà không cần HTTPS):
- Chọn phiên bản: `http://localhost:8000/legacy/`
- `v2.10`: `http://localhost:8000/` ↔ `http://localhost:8000/receiver.html`
- `v2.7`: `http://localhost:8000/legacy/v2.7/` ↔ `http://localhost:8000/legacy/v2.7/receiver.html`
- `v1`: `http://localhost:8000/legacy/v1/` ↔ `http://localhost:8000/legacy/v1/receiver.html`

> Muốn test **bản cũ bất kỳ trên GitHub mà không dùng Git** (tải offline): mở repo trên GitHub → chọn commit mong muốn (`f9da7f6`, `154907f`, `71cd735`, ...) → bấm **Browse files** → **Code → Download ZIP** → giải nén vào 1 thư mục riêng rồi chạy `python3 -m http.server 8000` (hoặc đổi cổng `8001` để mở song song 2 bản).

> **Quan trọng cho điện thoại:** iPhone/Android **không cho bật Micro** qua `http://192.168.x.x`. Muốn test 2 điện thoại thật, hãy dùng **Cách A (GitHub Pages HTTPS)**.

---

## 2. Ma trận A/B test 4 tổ hợp (cô lập lỗi nhanh)

Trước mỗi lượt test:
- Đóng hết tab `receiver.html` cũ cùng Mã phòng (nếu không sẽ báo `unavailable-id`).
- Nên đặt 1 Mã phòng sạch (vd `test01` hoặc `8888`) giống nhau ở cả 2 máy.
- Trên Bên Gọi (`index.html`), bấm `*#00#` → **Gọi** → bấm **`1. Cấp quyền Micro trước`**.

| Lượt | Bên Gọi | Bên Nghe | Ý nghĩa kết quả |
|---|---|---|---|
| **1** | `v1` | `v1` | Xác nhận mạng & 2 thiết bị có gọi 2 chiều được trên bản gốc không. Nếu lượt này **cũng lỗi** → lỗi do mạng (4G/NAT), quyền Micro, hoặc thiết bị. |
| **2** | `v2.10` | `v2.10` | Mục tiêu chính. Nếu **OK** → xung đột đã được xử lý triệt để. |
| **3** | `v2.10` | `v1` | Chỉ chạy khi lượt 2 lỗi: nếu lượt 3 **OK** thì lỗi nằm ở phía **Bên Nghe (`v2.10/receiver.html`)**. |
| **4** | `v1` | `v2.10` | Chỉ chạy khi lượt 2 lỗi: nếu lượt 4 **OK** thì lỗi nằm ở phía **Bên Gọi (`v2.10/index.html`)**. |

*Ghi chú:* Nếu cần kiểm chứng riêng mốc PR #3, chạy thêm `v2.7` ↔ `v2.7`.

---

## 3. Bộ test lỗi âm thanh 2 chiều (checklist chi tiết)

Dùng kèm kết quả hiển thị ở dòng **`#rtcDiag`** trên `receiver.html` (`v2.10`):
Ví dụ trạng thái tốt:
`ICE: connected (srflx→srflx) · Gửi: 45KB · Nhận: 42KB · Loa: đang phát`

| ID | Kịch bản test | Cách thực hiện | Đạt khi |
|---|---|---|---|
| **A1** | Cấp quyền mic trước khi gọi | Mở `*#00#` → bấm **`1. Cấp quyền Micro trước`** → Cho phép. | Hiện thông báo xanh; nếu lỗi sẽ in rõ `lastMicError` (vd `NotAllowedError`). |
| **A2** | Gọi cùng Wi-Fi (2 máy) | Cả 2 máy dùng cùng Wi-Fi → Bên Nghe **`Bắt đầu trực`** → Bên Gọi gọi `0912345678` → **`Nghe máy`** → nói thử mỗi bên ~10 giây. | Hết tiếng tút chờ, nghe rõ 2 chiều, `Gửi KB` và `Nhận KB` đều tăng, `Loa: đang phát`. |
| **A3** | Gọi liên tiếp 2 cuộc (test giải phóng mic/audio) | Kết thúc cuộc 1, chờ 3 giây, gọi ngay cuộc 2 và nói thử 2 chiều. | Cuộc 2 vẫn nghe rõ 2 chiều, không bị câm 1 chiều hoặc treo `Đang gọi...`. |
| **A4** | Bấm `Nghe máy` rất nhanh | Ngay khi Bên Nghe vừa đổ chuông (chưa đầy 1 giây), bấm **`Nghe máy`** liền. | Không bị kẹt không tiếng; nếu trình duyệt chặn phát tiếng sẽ hiện nút **`Bật âm thanh`**. |
| **A5** | Tắt mic & Loa ngoài khi đang gọi | Bật/tắt **`Tắt tiếng`** (Bên Gọi), **`Tắt mic`** (Bên Nghe), **`Loa`**. | Bên bị tắt mic ngừng truyền tiếng; bật lại nghe rõ ngay; đổi `Loa` vẫn phát tiếp. |
| **A6** | Chạy nền rồi quay lại | Trên Bên Nghe, ẩn trình duyệt ~10 giây rồi quay lại và nhận cuộc gọi mới. | Track mic chết (nếu OS thu hồi) được tự động xin lại khi bấm **`Nghe máy`**. |
| **A7** | Test khác mạng (Wi-Fi ↔ 4G/5G) | 1 máy dùng Wi-Fi, 1 máy dùng 4G/5G → gọi thử. | Nếu STUN không xuyên được NAT (`ICE: failed`), kiểm tra bằng cách nhập **cấu hình TURN riêng** ở cả 2 máy. |

---

## 4. Bảng bắt lỗi nhanh theo triệu chứng

| Triệu chứng | Dấu hiệu kiểm tra (`#rtcDiag` / Console) | Nguyên nhân & Cách xử lý |
|---|---|---|
| Đổ chuông nhưng **không nghe cả 2 chiều** | `ICE: failed` hoặc kẹt `ICE: checking`, `Gửi: 0KB · Nhận: 0KB` | Mạng di động/firewall chặn P2P (symmetric NAT). Thử chuyển cả 2 máy về **cùng Wi-Fi** để xác nhận; nếu cần gọi khác mạng ổn định, nhập **JSON TURN riêng** (vd Metered/Coturn tài khoản thật) giống nhau ở cả `*#00#` và `receiver.html` rồi bấm **`Bắt đầu trực`** lại. |
| Bên Gọi nói **Bên Nghe không nghe** | `Nhận: 0KB` hoặc `⚠ Bên Gọi chưa có Micro!` | Bên Gọi chưa cấp quyền Micro hoặc mở bằng HTTP. Mở `*#00#` → **`1. Cấp quyền Micro trước`**, kiểm tra dòng lỗi đỏ nếu có. |
| Bên Nghe nói **Bên Gọi không nghe** | `Gửi: 0KB` hoặc `[Receiver MediaCall error]` | Mic Bên Nghe bị tắt/thu hồi hoặc trình duyệt chặn Micro. Tắt tab, mở lại `receiver.html`, bấm **`Bắt đầu trực`** và cho phép Micro. |
| Báo kết nối nhưng **không ra tiếng loa** | `Nhận: >0KB` nhưng **`Loa: dừng`** | Trình duyệt chặn autoplay. Trên Bên Nghe bấm nút **`Bật âm thanh`**; trên Bên Gọi chạm 1 lần vào màn hình (hoặc bấm `Loa`). Kiểm tra thêm công tắc im lặng trên iPhone, âm lượng media, và tai nghe Bluetooth. |
| Bấm gọi báo **`unavailable-id`** | Trạng thái Bên Nghe báo mã phòng đang có máy khác trực | Có tab/máy cũ đang mở cùng Mã phòng. Đóng tab cũ hoặc đổi Mã phòng mới (vd `9999`) ở cả 2 máy. |
| Kẹt `Đang gọi...` hoặc **`Không thể kết nối`** | Console có `[Caller Peer error]` | Mất mạng hoặc server tín hiệu PeerJS tạm chậm. Tải lại trang, kiểm tra `v2.10` (mạng ổn định thì log mới ghi `not_connected`, không bị lẫn thành sai số). |
| Vẫn thấy giao diện/hành vi bản cũ | DevTools → Application → Cache Storage khác `phone-app-v2.10` | Mở app **2 lần** hoặc Clear Site Data / test bằng **tab ẩn danh**. |

---

## 5. Cách gửi báo cáo lỗi để sửa nhanh nhất

Nếu vẫn còn lỗi, chỉ cần copy gửi lại 5 dòng sau:
```text
- Tổ hợp phiên bản: (vd v2.10 gọi <-> v2.10 nghe, hoặc v1 <-> v1)
- Thiết bị + trình duyệt: (vd OPPO ColorOS Chrome / iPhone Safari)
- Mạng: (cùng Wi-Fi / khác Wi-Fi / Wi-Fi <-> 4G)
- Dòng #rtcDiag trên receiver.html: (copy nguyên văn)
- Triệu chứng + lỗi đỏ Console (nếu có):
```

---

## 6. Dọn dẹp thư mục `legacy/` (tùy chọn)

Khi đã test xong và không còn cần giữ link bản cũ trên GitHub Pages, chỉ cần xóa thư mục `legacy/` và gỡ mục liên kết tương ứng trong `README.md` (lịch sử Git vẫn giữ toàn bộ các commit gốc `f9da7f6`, `154907f`, `71cd735`).
