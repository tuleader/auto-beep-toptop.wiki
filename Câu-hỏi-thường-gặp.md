# Câu hỏi thường gặp

**Chip Captcha báo "hết lượt — cần token".**
Gói giải captcha của tác giả đã hết lượt hoặc hết hạn. Hai cách: (1) vào *Cài đặt → Token captcha dự phòng*, dán API key omocaptcha của bạn, bấm *Kiểm tra*; (2) chờ tác giả tự nạp lại gói mặc định.

**Tài khoản báo "Chưa kiểm tra" dù đã bấm kiểm tra.**
App không vào được TikTok qua proxy (proxy lỗi, hết giờ) nên **không kết luận** gì về tài khoản. Kiểm tra lại proxy ở tab Proxy tĩnh rồi chạy lại.

**Proxy vừa Live vừa "không rõ".**
"Không rõ" nghĩa là dịch vụ dò IP không trả lời kịp; app không đổi trạng thái cũ. Bấm kiểm tra lại sau vài phút.

**Beep báo "gửi" nhưng "xác nhận" bằng 0.**
Câu đã được gõ và Enter, nhưng đọc lại trang không thấy. Mở thư mục `%APPDATA%\AutoBeepTopTop\diagnostics` xem ảnh chụp: thường là TikTok giữ bình luận để duyệt, video tắt bình luận, hoặc tài khoản bị hạn chế. Nhật ký ghi câu trả lời của TikTok (`api=0` là đã nhận).

**Cửa sổ trình duyệt hiện "Chrome đang bị kiểm soát bởi phần mềm tự động"?**
Beep Browser không hiện dòng này. Nếu bạn chọn Google Chrome của máy và thấy dòng đó, hãy chuyển về Beep Browser trong Cài đặt.

**Có thể chạy bao nhiêu tài khoản không có proxy?**
Chạy được, nhưng tất cả dùng chung IP máy bạn. App khuyến nghị **tối đa 10**; vượt quá app vẫn cho chạy sau khi bạn xác nhận, rủi ro là của bạn.

**Tài khoản dùng Hotmail/Gmail, app có tự đọc OTP không?**
Không. App chỉ tự đọc mã từ hộp thư mail.tm. Với hộp thư khác, app báo để bạn nhập tay trong 2 phút.

**App có gửi dữ liệu của tôi đi đâu không?**
Không. Dữ liệu nằm trên máy bạn. Kết nối ra ngoài chỉ có TikTok (qua trình duyệt), proxy của bạn, dịch vụ captcha (chỉ gửi ảnh thử thách), hộp thư tạm (nếu dùng), và dịch vụ dò IP khi bạn bấm kiểm tra proxy. Chi tiết ở [[Điều khoản sử dụng]].

**Gỡ app rồi cài lại, dữ liệu còn không?**
Còn, vì thư mục `%APPDATA%\AutoBeepTopTop` không bị xoá khi gỡ.

**Tôi cần hỗ trợ.**
Nhắn Facebook: https://www.facebook.com/100017717225379 — kèm ảnh màn hình và nội dung nhật ký (tab Beep, khung đen dưới cùng).

## App báo "đã ghi nhận" nhưng người khác không thấy bình luận?

Đây là TikTok **ẩn bình luận của tài khoản đó với mọi người khác** (chỉ chính chủ nhìn thấy), không phải app gửi hỏng.
Đo ngày 25/09/2026 trên cùng một video: tài khoản "farm" gửi xong, app đọc lại thấy, tổng bình luận trong phiên của nó tăng
318→319, nhưng tài khoản khác mở video vẫn thấy 318 và không có câu đó; tài khoản thật gửi thì tổng tăng 317→318 và ai cũng thấy.

Cách nhận biết: mở video bằng **một tài khoản khác** (hoặc trình duyệt ẩn danh) và tìm câu vừa gửi. Cách giảm: dùng tài khoản
có lịch sử hoạt động thật, proxy sạch, nội dung không lặp lại và không quá quảng cáo, nhịp Beep chậm.

## Đang chạy thì báo "Đăng nhập đã hết hạn"?

TikTok đã huỷ phiên đăng nhập giữa chừng. App tự đăng nhập lại bằng mật khẩu (và mã 2FA nếu có) rồi gửi lại câu đó một lần;
nếu đăng nhập lại thất bại, job dừng và tài khoản được đánh dấu để bạn xử lý. TikTok giới hạn khoảng 3 lần đăng nhập /10 phút
trên cùng một IP — gặp "Lỗi máy chủ nội bộ" thì đợi hơn 10 phút rồi chạy lại.
