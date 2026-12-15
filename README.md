# Lab 7 (Buổi 09) – CameraX, Runtime Permissions & ImageCapture

- **Sinh viên:** Võ Bảo Lân – MSSV: 2500116096
- **Lớp:** CNTT K25 – VLSC
- **Môn:** Phát triển Ứng dụng Di động (Mobile App) Tích hợp AI
- **Package:** `vn.edu.vlsc.lab7`

## Mô tả ứng dụng
Ứng dụng quản lý Camera thời gian thực sử dụng Jetpack CameraX:
- Xin quyền truy cập Camera theo quy trình Runtime Permissions an toàn (`registerForActivityResult`).
- Hiển thị khung xem trước thời gian thực (`PreviewView`) đồng bộ theo vòng đời `LifecycleOwner`.
- Chụp ảnh tĩnh bằng `ImageCapture`, chuyển đổi từ `ImageProxy` sang `Bitmap` đúng chiều xoay (`rotationDegrees`), giảm mẫu (`inSampleSize = 2`), hiển thị thumbnail xem trước và gọi `image.close()` trong `finally`.
- Hỗ trợ chuyển đổi Camera trước/sau (`switchCamera`).

## Ảnh chụp màn hình
<!-- Chèn 2–3 ảnh chụp màn hình: Preview, sau khi chụp, thông báo từ chối quyền -->
![CameraX Preview](screenshot_preview.png)

![Sau khi chụp ảnh](screenshot_capture.png)

![Thông báo từ chối quyền](screenshot_denied.png)

## Cách chạy
1. Mở project `Lab7_2500116096` bằng Android Studio.
2. Nhấn **Sync Now** để tải các thư viện CameraX.
3. Chạy ứng dụng trên máy ảo AVD (đã cấu hình Camera: Emulated hoặc VirtualScene) hoặc thiết bị thật bằng tổ hợp phím `Shift + F10`.
