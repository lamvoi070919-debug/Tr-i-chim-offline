QUẢN LÝ TRẠI CHIM CÂU – BẢN OFFLINE ĐẦY ĐỦ

Tệp trong gói:
- index.html: ứng dụng chính, chứa các phân hệ quản lý.
- manifest.webmanifest: thông tin cài ứng dụng.
- sw.js: bộ nhớ đệm để mở ứng dụng khi offline.
- README_VI.txt: hướng dẫn cài đặt và lưu dữ liệu.

CÀI TRÊN GITHUB
1. Mở kho https://github.com/lamvoi070919-debug/Tr-i-chim-offline
2. Thay file index.html cũ bằng index.html mới ở gói này.
3. Giữ manifest.webmanifest và sw.js (có thể thay bằng bản cùng tên trong gói).
4. Commit changes.
5. Trong Settings > Pages, chọn Deploy from a branch, branch main, folder /(root), Save nếu chưa cấu hình.

MỞ TRÊN IPHONE
1. Mở https://lamvoi070919-debug.github.io/Tr-i-chim-offline/ bằng Safari.
2. Chờ tải trang lần đầu khi có mạng.
3. Chọn nút Chia sẻ > Thêm vào Màn hình chính.
4. Mở ứng dụng từ biểu tượng ngoài màn hình chính.
5. Sau lần tải đầu, ứng dụng có thể mở khi mất mạng; cần có mạng khi cập nhật phiên bản mới.

LƯU DỮ LIỆU
- Mỗi lần bấm lưu, dữ liệu được ghi vào IndexedDB trên iPhone.
- Không có đăng nhập, không gửi dữ liệu lên Firebase/máy chủ.
- Không xóa dữ liệu website trong Safari, không xóa lịch sử và dữ liệu trang web nếu chưa sao lưu.
- Tải bản sao lưu JSON mỗi tuần một lần tại Cài đặt > Sao lưu.
- Lưu file JSON vào ứng dụng Tệp (Files), iCloud Drive hoặc nơi an toàn khác.
- Khi đổi điện thoại hoặc cài lại Safari, dùng chức năng Khôi phục JSON.

LƯU Ý
- Bản này kế thừa bộ chức năng và cấu trúc dữ liệu của bản App chính ngày 05/12/2026 (17 phân hệ), đồng thời chuyển lưu trữ sang IndexedDB/offline. Bản này không dùng Firebase và không đồng bộ nhiều thiết bị.
- Mã ô: 001–1800. Ở Theo dõi tổ ấp có thể nhập dãy như 001-050, 061, 080-100.
- Danh sách chờ ghép chỉ mở khi ngày ấp đã đủ 16 ngày; tổ đã ghép hoặc đã bỏ ấp sẽ không còn trong danh sách chờ.
- Hãy thử với vài mã ô trước khi nhập dữ liệu sản xuất lớn. Tạo bản sao lưu trước khi khôi phục hoặc thay đổi dữ liệu.
