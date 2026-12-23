# Hướng dẫn build file APK cho MotoScenic VN

Môi trường tạo app không có kết nối internet để tải Android SDK/Gradle biên dịch file `.apk` nhị phân trực tiếp, nên bộ mã nguồn này đã được cấu hình sẵn **Capacitor 6** và **GitHub Actions** để bạn xuất file `.apk` dễ dàng chỉ trong vài phút.

## Những cải tiến đã khắc phục trong bản này
1. **Dò đường xe máy thực tế bằng Valhalla (`costing: "motorcycle"`):**
   - Bật `use_highways: 0.0` (né cao tốc), `use_tolls: 0.0` (né trạm thu phí), `use_trails: 0.12–0.35` (ưu tiên đường đèo/đường đẹp).
   - Giải mã polyline6 trực tiếp trong app và tự động chuyển sang OSRM dự phòng nếu máy chủ Valhalla bận.
2. **Giữ các chốt ép cung đường biển & đèo đẹp nhất:**
   - Ninh Thuận: **Hải đăng Mũi Dinh (ĐT701)** → Phan Rang → **Công viên đá / Vịnh Vĩnh Hy (ĐT702)**.
   - Khánh Hòa – Phú Yên: **Đèo Cả (Đại Lãnh) → Vịnh Vũng Rô → Tuy Hòa** (không chui hầm Đèo Cả).
3. **Ưu tiên cảnh đẹp tối đa:** Bỏ giới hạn quãng đường/thời gian khi gom điểm dừng đẹp và luôn giữ nguyên điểm đến khi bạn đổi loại cung đường.

## Cách 1: Build APK tự động trên GitHub (không cần cài Android Studio)
1. Giải nén file ZIP này và đẩy toàn bộ thư mục lên một repository GitHub mới (có thể để Private).
2. Vào tab **Actions** trên GitHub → chọn workflow **Build Android APK** → bấm **Run workflow**.
3. Đợi khoảng 2–4 phút, vào lần chạy vừa xong và tải file **MotoScenic-VN-debug-apk** (`app-debug.apk`) về điện thoại Android để cài đặt.

## Cách 2: Build trên máy tính cá nhân (Node.js + Android Studio)
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
Sau khi Android Studio mở lên, chọn menu **Build → Build Bundle(s) / APK(s) → Build APK(s)** để xuất file `app-debug.apk`.
