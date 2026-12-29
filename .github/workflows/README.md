# VocabLock — Ứng dụng Android mở khóa bằng từ vựng tiếng Anh

## Tính năng chính
- **Hiển thị câu hỏi khi mở khóa điện thoại** (lắng nghe sự kiện `ACTION_USER_PRESENT` qua Foreground Service).
- **2 chiều câu hỏi linh hoạt**: Anh → Việt, Việt → Anh, hoặc Ngẫu nhiên.
- **4 ô đáp án**, trả lời đúng mới đóng màn hình khóa để vào điện thoại (có nút giữ 3 giây thoát khẩn cấp để tránh kẹt máy).
- **Chọn trình độ CEFR**: `A1`, `A2`, `B1`, `B2`, `C1`, `C2` (chọn nhiều trình độ cùng lúc).
- **Lấy dữ liệu trực tuyến từ web**: tự lấy phiên âm IPA từ `api.dictionaryapi.dev` và nghĩa tiếng Việt từ `api.mymemory.translated.net`.
- **Lưu offline 10 từ gần nhất**: khi không có mạng hoặc lỗi kết nối, app tự lấy câu hỏi từ 10 từ gần nhất trong bộ nhớ đệm.

## Cách 1: Build APK tự động trên GitHub (không cần cài Android Studio)
1. Tạo một repository mới trên GitHub (ví dụ `VocabLock`).
2. Upload toàn bộ các file trong thư mục này lên repository (giữ nguyên thư mục `.github/workflows/build-apk.yml`).
3. Vào tab **Actions** → chọn workflow **Build Android APK** → bấm **Run workflow**.
4. Chờ vài phút chạy xong, tải artifact **VocabLock-debug-apk** về để lấy file `app-debug.apk`.
5. Cài file `.apk` lên điện thoại Android (bật cho phép cài đặt từ nguồn không xác định).

## Cách 2: Mở bằng Android Studio
1. Mở **Android Studio** → **Open** → chọn thư mục `VocabLockApp`.
2. Đợi Gradle sync hoàn tất (cần kết nối mạng lần đầu).
3. Chọn **Build** → **Build Bundle(s) / APK(s)** → **Build APK(s)**.
4. Lấy file APK tại `app/build/outputs/apk/debug/app-debug.apk`.

## Cài đặt quyền trên điện thoại sau khi cài APK
1. Mở **VocabLock** → bấm **Cấp quyền hiển thị trên ứng dụng khác** (`SYSTEM_ALERT_WINDOW`).
2. Vào Cài đặt điện thoại → Ứng dụng → **VocabLock** → Pin → chọn **Không hạn chế** (để hệ điều hành không tự tắt dịch vụ nền).
3. (Tùy máy Xiaomi/OPPO/Samsung) Bật thêm quyền **Tự khởi chạy (Auto-start)** và **Hiển thị cửa sổ pop-up khi chạy nền**.
4. Chọn trình độ (`A1`–`C2`), chế độ câu hỏi, bấm **Tải trước 10 từ mới từ web** (khuyến nghị), rồi bật công tắc **Bật khóa từ vựng**.
