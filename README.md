# auto-video-editor-pro
auto-video-editor-pro
# Danh sách Tính năng - Auto Video Editor Pro

**Auto Video Editor Pro** là một giải pháp toàn diện được thiết kế để tối ưu hóa quy trình sản xuất video, đặc biệt tập trung vào các thể loại truyện audio, hoạt hình Trung Quốc (Donghua) và nội dung re-up chuyên nghiệp.

## 1. Xử lý Video & Đồ họa
* **Thay đổi tỷ lệ khung hình (Aspect Ratio):** Hỗ trợ đa dạng tỷ lệ như 16:9 (Ngang), 9:16 (TikTok/Reels), 1:1 (Vuong), 4:3.
* **Chèn Logo thương hiệu:** Tự động chèn logo vào vị trí cố định với khả năng tùy chỉnh kích thước linh hoạt.
* **Mặt nạ làm mờ (Blur Mask):** Công nghệ che phủ các vùng không mong muốn (ví dụ: che logo gốc, che text cũ) bằng thuật toán `boxblur` của FFmpeg, hỗ trợ tùy chỉnh tọa độ (x, y) và kích thước (w, h).
* **Điều chỉnh âm lượng:** Kiểm soát độc lập âm lượng của video gốc và giọng đọc lồng tiếng (TTS) để đảm bảo âm thanh hài hòa.

## 2. Quản lý Phụ đề Thông minh
* **Hỗ trợ đa định dạng:** Làm việc mượt mà với file `.srt` và chuyển đổi sang `.ass` để có định dạng hiển thị đẹp hơn.
* **Trích xuất từ dự án CapCut:** Tự động đọc file dự án CapCut để lấy timeline và nội dung phụ đề gốc, giúp tiết kiệm hàng giờ gõ text thủ công.
* **Tùy chỉnh Style phụ đề:** * Hỗ trợ các font chữ chuyên dụng (AlfaSlab, Nep Gap, Roboto...).
    * Tùy chỉnh màu sắc (Primary Color) và màu viền (Outline Color).
    * Điều chỉnh kích thước font phù hợp với từng nền tảng.

## 3. Dịch thuật & Lồng tiếng (TTS)
* **Phong cách dịch đa dạng:** Tích hợp các bộ prompt tối ưu cho từng thể loại:
    * **Trung Quốc:** Tu tiên (dùng "ngươi" thay vì "nhữ"), Kiếm hiệp, Ngôn tình, Xuyên không.
    * **Anh/Hàn/Nhật:** Hiện đại, Trang trọng, Kịch tính.
* **Lồng tiếng AI (TikTok TTS):** Kết nối trực tiếp với API giọng đọc TikTok, bao gồm các giọng hot như:
    * `BV074_streaming` (Cô gái hoạt ngôn).
    * Hỗ trợ đa ngôn ngữ (Việt, Trung, Anh, Hàn, Nhật).
* **Đồng bộ Audio-Timeline:** Tự động tính toán độ dài câu thoại để khớp với timeline của phụ đề.

## 4. Chế độ Vận hành
* **Xử lý Đơn (Single Mode):** Cho phép xem trước (Preview) và tinh chỉnh kỹ lưỡng từng video.
* **Xử lý Hàng loạt (Batch Mode):** Import danh sách nhiều video, áp dụng chung một cấu hình và để máy tự động làm việc (Auto-render).
* **Ghép nối Video (Concat Mode):** Nối nhiều đoạn video ngắn thành một video dài hoàn chỉnh, hỗ trợ chèn nhạc nền và logo xuyên suốt.

## 5. Hệ thống & Hiệu suất
* **Quản lý cấu hình (Config Manager):** Tự động lưu lại các thiết lập gần nhất (font, màu sắc, session ID) để sử dụng cho lần sau.
* **Hệ thống Log Real-time:** Hiển thị chi tiết tiến trình xử lý, cảnh báo lỗi và thời gian dự kiến hoàn thành (ETA).
* **Môi trường độc lập:** Sử dụng Virtual Environment (Venv) và file `.bat` để cài đặt/khởi chạy chỉ với 1 click, không gây xung đột hệ thống.

---
*Tài liệu tính năng được cập nhật vào tháng 05/2026.*
