# Hướng dẫn đăng Video & Reels tự động lên Fanpage bằng Facebook Graph API

Tài liệu tổng hợp quy trình cấu hình App trên Meta for Developers, xuất bản trang chính sách qua GitHub Pages, lấy **Page Access Token vĩnh viễn** và gọi API đăng Video / Reels lên Fanpage **Góc AI An Toàn** (`PAGE_ID`: `1437318119463786`).

---

## 1. Tạo App & bật quyền trên Meta for Developers

1. Truy cập [Meta for Developers](https://developers.facebook.com/), tạo App mới (nếu có bước chọn trường hợp sử dụng, chọn **Quản lý nội dung > Quản lý mọi thứ trên Trang**).
2. Ở bước kết nối hồ sơ doanh nghiệp, có thể chọn **Tôi chưa muốn kết nối hồ sơ doanh nghiệp** nếu chỉ đăng cho Fanpage của chính bạn.
3. Vào **Cài đặt ứng dụng (App Settings) > Thông tin cơ bản (Basic)** để ghi lại:
   - `APP_ID` (ID ứng dụng)
   - `APP_SECRET` (Khóa bí mật của ứng dụng)
4. Vào **Trường hợp sử dụng (Use cases) > Quản lý mọi thứ trên Trang > Tùy chỉnh (Customize)** và bật đủ 3 quyền:
   - `pages_show_list`
   - `pages_read_engagement`
   - `pages_manage_posts`

---

## 2. Đưa trang Chính sách lên GitHub Pages & bật chế độ Live

Meta yêu cầu URL Chính sách quyền riêng tư (`Privacy Policy URL`) và URL Xóa dữ liệu (`User Data Deletion`) hợp lệ để bật chế độ **Live** (giúp bài đăng qua API hiển thị công khai với mọi người dùng, không bị giới hạn ở chế độ Development).

1. Tạo một repository **Public** trên GitHub, tải lên 2 file `privacy-policy.html` và `data-deletion.html` vào thư mục gốc (`root`), sau đó nhấn **Commit changes**.
2. Vào **Settings > Pages** của repository:
   - Mục **Branch**: chọn `main`, thư mục `/ (root)`.
   - Nhấn **Save** và đợi 1–2 phút để hệ thống cấp link dạng:
     - `https://<username>.github.io/<ten-repo>/privacy-policy.html`
     - `https://<username>.github.io/<ten-repo>/data-deletion.html`
3. Quay lại Meta for Developers > **Cài đặt ứng dụng > Thông tin cơ bản**:
   - Điền **App Domains**: `<username>.github.io`
   - Điền **Privacy Policy URL** và **User Data Deletion** bằng 2 link HTTPS vừa tạo.
   - Nhấn **Lưu thay đổi (Save Changes)**.
4. Chuyển trạng thái App sang **Trực tiếp (Live)** (qua nút gạt chế độ ứng dụng hoặc mục **Phát hành / Publish**).

---

## 3. Lấy Page Access Token vĩnh viễn

> **Lưu ý bảo mật:** Tuyệt đối không chia sẻ hoặc đẩy `PAGE_ACCESS_TOKEN` và `APP_SECRET` lên kho lưu trữ công khai. `PAGE_ID` là thông tin công khai.

### Cách A: Thao tác trực tiếp trên Graph API Explorer
1. Mở **Công cụ (Tools) > Graph API Explorer**, chọn đúng App của bạn ở góc phải.
2. Chọn **Người dùng hoặc Trang** là **Quay lại mã người dùng** (nếu đang chọn tên Trang), thêm đủ 3 quyền `pages_show_list`, `pages_read_engagement`, `pages_manage_posts` rồi bấm **Generate Access Token** để nhận **Short-lived User Token**.
3. Bấm biểu tượng **`i`** ngay trước ô mã truy cập > **Mở trong Công cụ mã truy cập** > bấm **Gia hạn mã truy cập (Extend Access Token)** để nhận **Long-lived User Token** (hạn 60 ngày).
4. Dán **Long-lived User Token** vào lại **Graph API Explorer**, đổi endpoint thành:
   ```text
   1437318119463786?fields=access_token
