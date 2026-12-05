QUẢN LÝ TRẠI CHIM – PWA OFFLINE (BẢN THỬ NGHIỆM)

Cài lên iPhone:
1. Đưa 3 tệp index.html, manifest.webmanifest, sw.js lên một nơi lưu trữ web có HTTPS (ví dụ GitHub Pages).
2. Mở đường dẫn website bằng Safari.
3. Chọn nút Chia sẻ -> Thêm vào MH chính.
4. Mở biểu tượng Trại chim ngoài màn hình chính.

Dùng offline:
- Mở app khi đang có mạng ít nhất một lần để trình duyệt tải bộ khung và service worker.
- Sau đó có thể bật chế độ máy bay và dùng các chức năng đã có.
- Dữ liệu được lưu trong IndexedDB của Safari trên thiết bị này.

Chức năng hiện có:
- Ghi trứng đẻ, trứng hỏng, chim nở, chim chết theo ngày; nhập nhiều lần cùng ngày sẽ cộng dồn.
- Dự báo trứng dùng được sau khi trừ tỷ lệ hỏng; số ô ấp dự kiến theo số trứng/ô (mặc định tạm 2).
- Nhập nhiều dãy hoặc mã ô bất kỳ trong danh sách tổ ấp.
- Sau đủ 16 ngày lịch kể từ ngày bắt đầu ấp, ô tự xuất hiện trong danh sách chờ ghép.
- Xác nhận ghép, mặc định 3 con/ô, thay đổi được số con.
- Bảng công việc hàng ngày và ghi chú công việc thủ công.
- Hồ sơ quản lý ô.
- Xuất và khôi phục bản sao lưu JSON.

LƯU Ý QUAN TRỌNG:
- Đây là bản PWA thử nghiệm, chưa phải app App Store.
- Dữ liệu chỉ nằm trên thiết bị/trình duyệt đang sử dụng, không có máy chủ đồng bộ.
- Không xóa dữ liệu Safari và không gỡ ứng dụng khi chưa xuất sao lưu.
- Tệp sao lưu hiện chưa được mã hóa; hãy giữ riêng tư.
- Chưa bao gồm đầy đủ các phân hệ nâng cao: chuyển tổ, bán chim, chi phí, theo dõi bố mẹ, lịch sử bệnh/chết chi tiết, báo cáo chuyên sâu, nhiều trang trại/tài khoản.
- Cần thử nghiệm thực tế trước khi nhập dữ liệu trại thật. Bản hiện tại là nền khởi đầu để tiếp tục phát triển.
