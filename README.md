# DND Car Screen

> Mở app lên là có màn **Cài đặt từng bước**: mỗi bước có nút nhảy thẳng tới đúng màn cài đặt, xong bước nào tự chuyển xanh.

Đưa ứng dụng trên điện thoại Android (YouTube, TikTok, Google Maps, Vietmap, Zalo…) lên màn hình zin của xe, chạy 1–3 app cùng lúc và chạm trực tiếp trên màn xe.

## Hai chế độ

| | Chế độ đơn giản | Chế độ nhiều app |
|---|---|---|
| Cần cài thêm | Không, chỉ app này | Shizuku |
| Số app trên màn xe | 1 (chiếu màn hình điện thoại) | 1–3 app cùng lúc |
| Điện thoại | Phải mở màn hình, nên xoay ngang | Có thể để yên |
| Quyền cần bật | Trợ năng + cho phép ghi màn hình | Quyền Shizuku |

App tự chọn: có Shizuku đang chạy thì dùng chế độ nhiều app, không có thì dùng chế độ đơn giản.

## Cách hoạt động (chế độ nhiều app)

- App hiện lên màn xe qua **cổng Android Auto** của xe (dạng app dẫn đường, cài ngoài Play Store).
- Mỗi ô trên màn xe là một **màn hình ảo** trên điện thoại. App bạn chọn chạy trong màn ảo đó.
- Hình của các màn ảo được ghép lại bằng OpenGL rồi đẩy lên màn xe.
- **Shizuku** cấp quyền shell để tạo màn ảo, mở app lên màn ảo và giả lập thao tác chạm. Không cần root.

## Build

1. Cài Android Studio (bản mới).
2. File → Open → chọn thư mục `DNDCarScreen`. Chờ Gradle sync xong.
3. Cắm điện thoại (đã bật USB debugging) và bấm Run ▶. Hoặc dùng Build → Build APK(s) rồi tự cài file APK.

## Cài đặt chế độ đơn giản (cho khách)

1. Cài APK.
2. Android Auto: bấm 10 lần vào "Phiên bản" → ⋮ → Cài đặt nhà phát triển → bật "Nguồn không xác định". Vào "Tùy chỉnh trình chạy" → bật DND Car Screen.
3. Mở DND Car Screen → bấm "Bật điều khiển cảm ứng" → bật DND Car Screen trong Trợ năng. Nếu máy báo "Cài đặt bị hạn chế": Cài đặt → Ứng dụng → DND Car Screen → ⋮ → "Cho phép cài đặt bị hạn chế".
4. Mỗi lần lên xe: bấm "Bắt đầu chiếu lên xe" → xoay ngang điện thoại → cắm vào xe → mở DND Car Screen trên màn xe.

## Cài đặt chế độ nhiều app (làm 1 lần)

1. Cài **Shizuku** từ Play Store, mở lên và bấm Start (dùng Gỡ lỗi không dây). Mỗi lần khởi động lại máy phải Start lại.
2. Mở **DND Car Screen** → bấm "Cấp quyền Shizuku" → chọn Cho phép.
3. Bật chế độ nhà phát triển trong Android Auto: vào cài đặt Android Auto, bấm 10 lần vào dòng "Phiên bản". Sau đó vào ⋮ → Cài đặt nhà phát triển → bật **Nguồn không xác định (Unknown sources)**.
4. Trong cài đặt Android Auto → **Tùy chỉnh trình chạy**, bật DND Car Screen.
5. Cắm điện thoại vào xe, mở DND Car Screen trên màn xe.

## Dùng trên màn xe

- Chạm vào một ô để chọn ô đó (có viền xanh).
- **⊞ Ứng dụng**: mở lưới app trong ô đang chọn.
- **▦ Bố cục**: đổi giữa 1 app, 2 app, 2 app to/nhỏ, 3 app.
- **◀ Quay lại**: nút Back cho ô đang chọn.
- Kéo hoặc vuốt trên màn xe sẽ cuộn ô đang chọn.
- Các app vừa dùng hiện ở thanh dưới, bấm vào là mở trong ô đang chọn.

## Giới hạn đã biết

- Chỉ chạy trên Android 10 trở lên. iPhone không làm được.
- Thao tác được: chạm, kéo, vuốt. **Chưa có** chạm giữ và zoom 2 ngón.
- Kéo/vuốt luôn bắt đầu từ giữa ô đang chọn, vì màn xe chỉ báo quãng đường kéo, không báo vị trí ngón tay.
- Một số màn xe chỉ gửi thao tác kéo khi đã bấm nút di chuyển bản đồ (biểu tượng ✥) ở góc màn hình.
- Android 12 trở xuống: để điện thoại không khóa màn hình trong lúc dùng.
- Netflix, FPT Play và app ngân hàng chặn quay màn hình nên sẽ hiện màn đen.
- Chạy 2–3 app cùng lúc thì điện thoại nóng và tốn pin.
- Google có thể thay đổi Android Auto làm app hỏng sau một lần cập nhật.

## Gỡ lỗi

Xem log bằng Logcat trong Android Studio, lọc theo `DNDCar` và `DNDShell`.

## Cấu trúc mã

| File | Việc |
|---|---|
| `car/CarMirrorService.kt` | Cổng vào màn xe, nhận Surface và thao tác chạm |
| `core/CarController.kt` | Chia ô, quản lý màn ảo, mở app, chuyển thao tác chạm |
| `core/Compositor.kt` | Ghép hình các màn ảo lên màn xe (OpenGL) |
| `shell/ShellService.kt` | Chạy bằng quyền shell: tạo màn ảo, mở app, giả lập chạm |
| `shell/ShellBridge.kt` | Kết nối tới ShellService qua Shizuku |
| `ui/DockActivity.kt` | Thanh dock dưới màn xe |
| `ui/LauncherActivity.kt` | Lưới chọn app trong mỗi ô |
| `ui/MainActivity.kt` | Màn hình cài đặt trên điện thoại |
