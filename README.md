# Thông Tin Pháo Binh — Mật Ngữ M82 & Tiêu Chuẩn Kỹ Thuật

- **Tác giả**: Phạm Tiến Đạt — Tiểu đoàn 1 - Lữ đoàn 96 - BTL Pháo Binh - Tên Lửa
- **Hoạt động**: 100% Offline, không cần kết nối Internet.

## Tính năng chính
1. **Dịch Mật Ngữ M82 hai chiều (Chữ ↔ Số)**:
   - Chuẩn 5 vành khóa M82 (LuPB96), hỗ trợ 4 Điện mẫu kiểm thử, lưới 5 cột, phân tích tọa độ từng tiếng và đổi nhanh dấu Hỏi/Ngã khi dịch ngược.
   - Bảng tra cứu M82 tương tác trực quan, hỗ trợ tìm kiếm và bấm ghép tọa độ trực tiếp.
2. **Tra cứu Tiêu chuẩn Kỹ thuật Chuyên ngành Thông tin (28 tiêu chuẩn)**:
   - Đầy đủ **11 tiêu chuẩn Hữu tuyến điện** (cá nhân & tập thể) và **17 tiêu chuẩn Vô tuyến điện** (cá nhân & tập thể).
   - Tích hợp **Đồng hồ bấm giờ & Bình điểm tự động** kèm hệ số cộng thêm theo Quy định chung I.B (tối đa +50%).
   - Tra cứu đầy đủ **Quy định chung & Cách bình điểm** (thang điểm 10).

## Hướng dẫn tạo 3 phiên bản PC (.exe), Android (.apk), iOS (.ipa) trên GitHub
1. Giải nén gói ZIP này và tải toàn bộ thư mục/tệp (giữ nguyên thư mục `.github/workflows/build-all.yml`) lên một Repository mới trên GitHub.
2. Vào mục **Actions** trên GitHub để theo dõi 3 luồng tự động biên dịch chạy song song:
   - `Build Windows PC (.exe)` → xuất `ThongTin_M82_Lu96_Portable.exe` & `ThongTin_M82_Lu96_Setup.exe`
   - `Build Android (.apk)` → xuất `ThongTin_M82_Lu96_Android.apk`
   - `Build iOS (.ipa unsigned)` → xuất `ThongTin_M82_Lu96_iOS_Unsigned.ipa` *(cài đặt qua AltStore / Sideloadly / TrollStore hoặc ký lại bằng chứng chỉ Apple Developer)*
3. Sau khoảng 5–10 phút, vào mục **Releases** (bên phải trang chủ Repository) để tải trực tiếp cả 3 phiên bản.
