# Culao

Culao thêm một "tai thỏ" ở cạnh trên màn hình Windows và làm đẹp taskbar. Trước đây app tên là HHTab.

- **Tai thỏ:** nhạc, việc cần làm, hẹn giờ, clipboard, thời tiết, quay màn hình. Dân lập trình có thêm trang đổi mã (JSON, JWT, Base64, màu, giờ Unix), trang localhost để xem và dừng cổng đang chạy, và trang hạn mức AI.
- **Taskbar:** icon nổi lên khi rê chuột, hạn mức Claude Code và Antigravity hiện ngay trên thanh, bong bóng quanh từng khu vực, hình wifi, âm lượng, pin kiểu mới, nền trong suốt. Bảng wifi, độ sáng, âm lượng cũng có dáng trong suốt hoặc giống iPhone. Mỗi thứ có công tắc riêng.

Chạy trên Windows 11 và Windows 10. Trên Windows 10 không có bong bóng, hình wifi, âm lượng, pin kiểu mới, mục tắt ngày giờ, nền trong suốt và canh icon ra giữa. Windows 10 không có bảng cài đặt nhanh như Windows 11, nên ở đó Culao mở bảng điều khiển của riêng mình.

**[Tải Culao.zip](https://github.com/tuonghoang19/HHTab/releases/latest/download/Culao.zip)**

## Mở lần đầu

1. Giải nén file vừa tải vào một chỗ cố định, ví dụ thư mục Documents.
2. Mở `Culao.exe`. Không cần cài đặt.
3. Windows có thể hiện bảng "Windows protected your PC" vì app chưa có chứng thư số trả phí. Bấm **More info**, rồi **Run anyway**. Máy đang bật Smart App Control thì có thể chặn hẳn app.

Hướng dẫn dùng và các phím tắt nằm trong file `Huong dan.txt` đi kèm.

## Cập nhật

Khi có bản mới, tai thỏ hiện nút **Cập nhật**. Bấm vào là app tự tải và mở lại, việc cần làm và cài đặt giữ nguyên. Muốn kiểm tra ngay thì vào Cài đặt, mục Chung.

## Góp ý

Thấy lỗi hay muốn thêm gì thì vào Cài đặt, mục Góp ý, chọn vài câu rồi bấm gửi. Không cần tài khoản.

## Hạn mức AI lấy từ đâu

Culao chạy ngầm chính Claude Code và Antigravity mà bạn đã cài và đăng nhập, bằng lệnh xem hạn mức có sẵn của chúng, rồi đọc kết quả in ra. Lệnh này không tốn hạn mức. Culao không đọc mật khẩu hay mã đăng nhập. Culao không thuộc Anthropic hay Google.

## App dùng mạng để làm gì

- Tìm lời bài hát: gửi tên bài và ca sĩ tới lrclib.net. Tắt được trong Cài đặt.
- Thời tiết: gửi vị trí thành phố bạn chọn tới Open-Meteo.
- Tỉ giá: lấy từ ExchangeRate-API.
- Tìm bản mới: hỏi GitHub vài giờ một lần. Tắt được trong Cài đặt.
- Góp ý: mở mục này thì app đọc câu hỏi từ một form Google. Khi bạn bấm gửi, câu trả lời, phiên bản Culao và phiên bản Windows được gửi về form đó.
