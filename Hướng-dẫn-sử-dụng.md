# Hướng dẫn sử dụng

Thứ tự làm việc gợi ý: **Proxy tĩnh → Tài khoản → Beep**. Cài đặt chỉ cần đụng tới khi muốn đổi trình duyệt, số luồng hay nhập token captcha riêng.

---

## 1. Proxy tĩnh

**Thêm proxy:** bấm *Thêm proxy*, dán mỗi dòng một proxy. Nhận các dạng:

```
103.1.2.3:8080
103.1.2.4:8080:user:pass
user:pass:103.1.2.5:3128
socks5://45.1.1.1:1080
socks5://user:pass@45.1.1.1:1080
```

Không ghi loại thì dùng loại chọn ở ô *Loại mặc định* (HTTP). Proxy trùng (cùng loại/host/cổng/user/pass) bị bỏ qua và báo số lượng.

**Kiểm tra proxy:** chọn dòng → *Kiểm tra proxy*. App đi qua chính proxy đó, 10 proxy cùng lúc, tối đa 10 giây mỗi lượt, thử lại 1 lần. Kết quả:

| Trạng thái | Nghĩa |
|---|---|
| **Live** | đọc được IP ra qua proxy; kèm quốc gia, thành phố, độ trễ |
| **Die** | proxy tự từ chối kết nối (từ chối, sai mật khẩu…) |
| **Chưa kiểm tra / giữ nguyên** | không đọc được (hết giờ, dịch vụ dò IP bận) — app **không** đoán |

Cột *Tài khoản dùng* cho biết proxy đang gắn với bao nhiêu tài khoản. Xoá proxy sẽ gỡ nó khỏi các tài khoản đó (app hỏi trước).

---

## 2. Tài khoản

**Thêm tài khoản:** bấm *Thêm tài khoản*, dán mỗi dòng một tài khoản theo thứ tự:

```
username|password|2fa|email|pass_email|cookie|proxy
```

- Trường phía sau để trống được. Ví dụ tối thiểu: `nick1|matkhau`.
- `2fa`: mã bí mật TOTP (có/không có khoảng trắng đều được).
- `email` + `pass_email`: hộp thư nhận mã xác minh. App tự đọc mã với hộp thư **mail.tm** (và các domain của mail.tm); hộp thư khác thì app sẽ nhờ bạn nhập tay (xem mục 4).
- `cookie`: JSON cookie xuất từ trình duyệt hoặc dạng `a=1; sessionid=…`.
- `proxy`: dạng như ở mục 1; app tự thêm vào kho proxy và gán.
- Dán lại một username đã có → **cập nhật** các trường không trống, không tạo bản trùng.

**Kiểm tra tài khoản:** chọn dòng → *Kiểm tra tài khoản*. Mỗi tài khoản mở một cửa sổ trình duyệt riêng, qua proxy riêng, nạp cookie, vào TikTok, chờ trang dựng xong rồi mới kết luận:

| Trạng thái | Nghĩa |
|---|---|
| **Live** | đã đăng nhập; cookie mới nhất được lưu lại |
| **Die** | cookie chết và đăng nhập mật khẩu không thành |
| **Cần xác minh** | TikTok đòi xác minh (OTP/2FA/captcha) mà chưa xong |
| **Chưa kiểm tra** | không đọc được trạng thái (mạng/proxy) — app giữ nguyên |

**Cập nhật thông tin:** chọn một tài khoản → *Cập nhật thông tin* (hoặc nhấp đúp vào dòng) để đổi mật khẩu, email, mật khẩu email, mã 2FA, ghi chú. Mỗi lần chỉ sửa được **một** tài khoản: chọn nhiều thì nút này tắt.

**Gán proxy:** làm ở trang **Proxy tĩnh**: chọn các proxy → *Gán cho tài khoản* → tick các tài khoản sẽ nhận → chọn chế độ: *một proxy – một tài khoản*, *chia đều xoay vòng*, *một proxy – N tài khoản*, *ngẫu nhiên*. Tài khoản đã có proxy sẽ được đổi sang proxy mới.

**Tài khoản không có proxy** vẫn chạy được bằng IP thật của máy: app hỏi xác nhận và khuyến nghị **không quá 10 tài khoản** như vậy trên một IP. Proxy đang *Die* thì app từ chối chạy.

**Mở trình duyệt:** mở cửa sổ của tài khoản để bạn thao tác tay (đăng nhập, xem thông báo…). Cửa sổ này đóng khi bạn đóng app.

**Xuất:** sao chép các dòng đã chọn vào clipboard đúng định dạng nhập, để sao lưu hoặc chuyển máy.

---

## 3. Beep (bình luận tự động)

### Chọn mục tiêu
- **Beep theo UID**: mỗi dòng một UID TikTok (`tiktok.official` hoặc `@tiktok.official`). App vào trang cá nhân, chọn ngẫu nhiên video **không bị ghim**, bỏ qua video tắt bình luận, Beep rồi đóng video và chọn video kế. Ô *Mỗi UID Beep từ … đến … video* quyết định số video mỗi UID.
- **Beep theo video**: mỗi dòng một link `https://www.tiktok.com/@user/video/…`.
- *Không Beep lại video đã Beep*: dựa trên nhật ký của từng tài khoản qua mọi lần chạy.

### Tài khoản Beep
Tick các tài khoản sẽ chạy. Mặc định chỉ tài khoản có proxy mới chọn được (tuỳ chọn *Chỉ chạy tài khoản đã gắn proxy* ở mục Nâng cao); tắt tuỳ chọn này thì tài khoản không có proxy cũng chọn được và chạy bằng IP thật của máy (nhãn *IP thật*). Proxy Die thì không bao giờ chọn được.

### Phong cách Beep
- *Beep kết hợp biểu tượng cảm xúc*: thêm một emoji ngẫu nhiên vui vẻ hoặc tức giận cuối câu.
- *Tự động tag chủ video*: thêm `@uid` đầu câu (chỉ khi Beep theo UID).
- *Xem video / thả tym trước khi Beep*: tuỳ chọn tương tác thật trước khi gửi bình luận.
- *Chọn câu*: ngẫu nhiên hoặc theo thứ tự (xoay vòng). Muốn câu đã gửi tự rời kho thì bật *Tự xoá cmt đã gửi khỏi kho* ở mục Nâng cao (mặc định tắt).

### Cấu hình nội dung
Dán kho câu, **mỗi dòng một câu**, hoặc *Nạp từ file .txt* (UTF-8). Tiếng Việt có dấu và emoji đều được gõ nguyên vẹn bằng bàn phím thật.

### Nâng cao
- *Chỉ chạy tài khoản đã gắn proxy* (bật sẵn): tài khoản không có proxy bị **bỏ qua kèm thông báo**. Tắt đi thì tài khoản đó chạy bằng IP thật của máy — nên giữ không quá 10 tài khoản như vậy.
- *Tự xoá cmt đã gửi khỏi kho* (mặc định tắt): câu rời kho ngay khi app gửi nó đi (chế độ *không ngừng nghỉ* luôn bật và không tắt được). *Tự xoá link/UID sau khi Beep thành công* (mặc định tắt): mục tiêu rời danh sách khi TikTok đã xác nhận nhận ít nhất một câu trên mục tiêu đó. Cả hai vẫn chạy khi bạn đang ở trang khác của app.
- Sau khi Beep, trình duyệt **luôn ở lại đúng video vừa bình luận** từ … đến … giây (tối thiểu 3) rồi mới chuyển mục tiêu kế.
- Tự giải captcha, tự dừng tài khoản bị khoá — bật sẵn.
- *Tự động dừng khi captcha không giải được*: một captcha không qua được sẽ dừng cả đợt.

### Thời gian Beep
- Chọn một trong hai chế độ chạy: **Beep không thương tiếc** (mỗi video từ … đến … cmt rồi chuyển video kế) hoặc **Beep không ngừng nghỉ** (chạy lặp tới khi hết kho câu).
- *Beep sau mỗi từ … đến … giây*: nghỉ ngẫu nhiên giữa hai câu.

### Chạy
- **BẮT ĐẦU BEEP**: app hỏi xác nhận rồi mở N cửa sổ (N = *Số luồng* trong Cài đặt), xếp lưới trên màn hình.
- **DỪNG**: kết thúc sau bước hiện tại, đóng trình duyệt.

### Đọc kết quả
Bảng dưới cùng hiện từng tài khoản: pha đang làm (mở trình duyệt, kiểm tra phiên, đăng nhập, **chờ bạn nhập mã · đếm ngược**, đang Beep, đóng), **Đã gửi / thử**, video gần nhất, lỗi.

> Một câu tính là **đã gửi** khi TikTok xác nhận đã nhận. TikTok từ chối thì là **lỗi**; TikTok không trả lời thì ghi **không rõ** (không tính là đã gửi, cũng không tính là lỗi). App **không** kiểm tra bình luận có hiển thị công khai hay không — TikTok có thể ẩn bình luận của một số tài khoản với người khác (xem [[Câu hỏi thường gặp]]).

---

## 4. Khi TikTok đòi mã xác minh

Nếu đăng nhập gặp mã OTP email, 2FA hay màn xác minh mà app không tự đọc được:
1. App hiện thông báo *Cần bạn nhập mã: <tài khoản>* và **giữ cửa sổ trình duyệt mở**.
2. Bạn nhập mã trực tiếp vào cửa sổ đó.
3. App chờ tối đa **2 phút** (kết thúc sớm ngay khi thấy đã đăng nhập), rồi tiếp tục quy trình. Không kịp thì tài khoản được đánh dấu *Cần xác minh*, bạn chạy lại sau.

Với hộp thư **mail.tm** (và các domain của mail.tm), app tự đọc mã, không cần bạn làm gì.

---

## 5. Cài đặt

| Mục | Ý nghĩa |
|---|---|
| **Trình duyệt** | *Beep Browser đi kèm* (mặc định, profile riêng cho từng tài khoản) hoặc *Google Chrome của máy*. |
| Múi giờ | chỉ áp dụng cho Beep Browser; nên khớp vị trí proxy (`Asia/Ho_Chi_Minh`). |
| Đường dẫn chrome.exe | chỉ điền khi muốn ép dùng một file cụ thể. |
| Số luồng | số cửa sổ chạy cùng lúc. 3–5 là hợp lý cho máy 16 GB. |
| Chờ giữa hai lần mở | giây nghỉ giữa hai lần mở trình duyệt. |
| **Token captcha dự phòng** | app dùng gói của tác giả trước; khi gói hết lượt hoặc hết hạn, app báo và dùng token omocaptcha bạn dán ở đây. *Kiểm tra* hiện số lượt còn lại và ngày hết hạn của cả hai. |

---

## 6. Ủng hộ tác giả

Nút **Ủng hộ tác giả** ở thanh bên mở banner giải thích: bản hiện tại là bản beta, đóng góp là một phần thúc đẩy để tác giả hoàn thiện bản chính thức; kèm mã VietQR (TPBank · TA NGOC TU · 0066 6777 888, nội dung `Moi cafe Auto Beep Toptop` điền sẵn) và số lượt captcha còn lại của gói tác giả (thông tin tham khảo, không phải lý do ủng hộ). Ủng hộ là tự nguyện, không kèm quyền lợi.
