# Kính Lúp Lịch Sử – Android

Dự án đóng gói giao diện HTML thành ứng dụng Android bằng Capacitor và GitHub Actions.

## Tạo APK trên GitHub

1. Tạo repository mới trên GitHub.
2. Giải nén toàn bộ ZIP này và tải các thư mục/tệp bên trong lên repository (ở thư mục gốc).
3. Vào **Actions**. Nếu GitHub yêu cầu, chọn **I understand my workflows, go ahead and enable them**.
4. Chọn workflow **Build Android APK** → **Run workflow** (hoặc đợi workflow tự chạy sau khi push).
5. Mở lần chạy mới nhất khi có dấu ✓ xanh, kéo xuống **Artifacts** và tải `kinh-lup-lich-su-debug-apk`.
6. Giải nén artifact, lấy `app-debug.apk`, chép sang điện thoại Android và cài đặt. Có thể cần cho phép cài ứng dụng từ nguồn này.

## Cấu hình Gemini API

Trong `www/index.html`, tìm dòng:

```js
const apiKey = "YOUR_GEMINI_API_KEY";
```

Thay bằng Gemini API key của bạn trước khi tải lên GitHub.

**Lưu ý bảo mật:** APK và mã HTML phía trình duyệt có thể bị trích xuất; không nên nhúng API key cá nhân trong ứng dụng phát hành rộng rãi. Tốt nhất dùng máy chủ trung gian để giữ API key ở phía máy chủ, đồng thời đặt giới hạn/quota cho key. API key từng có trong tệp HTML bạn gửi đã bị lộ trong mã nguồn; hãy thu hồi/tạo key mới trước khi tiếp tục và tuyệt đối không đưa key cũ lên GitHub.

## Ghi chú

- Đây là APK debug để thử nghiệm, chưa phải bản phát hành ký số (release).
- Ứng dụng cần Internet để gọi Gemini và dịch vụ đọc tiếng Việt dự phòng.
- Camera cần quyền truy cập camera của Android. Nếu màn hình camera không hoạt động trong bản APK, cần bổ sung xử lý quyền camera native cho WebView/Capacitor trên thiết bị cụ thể.
- Thư viện Tailwind, Google Fonts và Font Awesome hiện đang được tải từ Internet, nên một số giao diện có thể cần mạng.
