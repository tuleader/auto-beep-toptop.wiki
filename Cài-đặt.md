# Cài đặt

## Yêu cầu máy

| | Tối thiểu | Khuyến nghị |
|---|---|---|
| Hệ điều hành | Windows 10 64-bit | Windows 11 |
| RAM | 8 GB | 16 GB trở lên (mỗi cửa sổ trình duyệt chạy song song tốn 300–500 MB) |
| Ổ đĩa trống | 1,5 GB | 3 GB (thêm profile trình duyệt cho từng tài khoản) |
| Mạng | Internet ổn định | Proxy tĩnh riêng cho từng tài khoản |
| Khác | Không cần cài Chrome (Beep Browser đi kèm). Nếu muốn dùng Google Chrome của máy thì cần cài sẵn. |

## Các bước

1. Vào https://github.com/tuleader/auto-beep-toptop/releases/latest, tải **`AutoBeepTopTop-Setup-<phiên bản>.exe`** (~213 MB).
2. Chạy file vừa tải. Windows SmartScreen có thể hiện cảnh báo vì bộ cài chưa ký số: bấm **More info → Run anyway**.
3. Chọn thư mục cài (mặc định `%LOCALAPPDATA%\Programs\Auto Beep TopTop`), không cần quyền quản trị. Bộ cài tạo lối tắt trên Desktop và Start Menu.
4. Mở **Auto Beep TopTop**. Lần đầu mở, app hiện **Điều khoản sử dụng**: cuộn xuống cuối, tick hai ô, bấm **Đồng ý**. Bấm *Không đồng ý* thì app đóng.
5. Vào **Cài đặt** kiểm tra dòng *Đang dùng: Beep Browser v148…* và chip **Captcha: còn N lượt** ở góc dưới thanh bên. Nếu chip báo *chưa có khoá* hoặc *hết lượt*, xem [[Câu hỏi thường gặp]].

## Dữ liệu nằm ở đâu

Mọi dữ liệu nằm trong `%APPDATA%\AutoBeepTopTop` (mở nhanh từ **Cài đặt → thư mục dữ liệu của app**):

| Thư mục / file | Nội dung |
|---|---|
| `auto-beep-toptop.sqlite` | tài khoản, proxy, cấu hình, nhật ký Beep |
| `profiles\<tài khoản>` | hồ sơ trình duyệt riêng của từng tài khoản (cookie, cache) |
| `diagnostics\` | ảnh chụp + HTML khi một câu Beep không đọc lại được |

Không có gì được gửi tới tác giả. Gỡ app **không** xoá thư mục này — bạn tự xoá nếu muốn.

## Nâng cấp

Tải bộ cài mới và chạy đè; dữ liệu giữ nguyên. Điều khoản chỉ hỏi một lần lúc cài; bản cập nhật (nếu có) xem lại ở liên kết *Điều khoản* cuối thanh bên.

## Gỡ cài đặt

Windows *Settings → Apps → Auto Beep TopTop → Uninstall*, hoặc chạy `Uninstall Auto Beep TopTop.exe` trong thư mục cài.
