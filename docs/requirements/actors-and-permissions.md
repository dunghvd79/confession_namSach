# Actors & Phân quyền

> Chuyển từ `ACTORS.md` (bản gốc 28/11/2026) và cập nhật theo các quyết định D-01 đến D-20.
> Role `USER` thay cho `STUDENT` (D-19).

## 1. Actors

### Actor chính

| Actor | Role (code) | Mô tả |
|---|---|---|
| **Guest** | `GUEST` | Chưa đăng nhập. Chỉ đọc và tìm kiếm kho confession. |
| **User** | `USER` | Đã đăng nhập Google (thường là học sinh, nhưng không giới hạn). Gửi bài, tương tác. |
| **Moderator** | `MODERATOR` | Thầy cô / người quản lý do Super Admin cấp quyền. Kiểm duyệt nội dung hằng ngày. |
| **Super Admin** | `SUPER_ADMIN` | Chủ dự án, toàn quyền hệ thống. |

### Actor phụ (🔜 để sau)

| Actor | Vai trò |
|---|---|
| **AI Moderation Service** | Tự gắn chủ đề và cảnh báo nội dung xấu trước khi bài đến tay Moderator. |
| **Scheduler** | Chạy tác vụ hẹn giờ, ví dụ đăng bài đã duyệt. |
| **Facebook Page** | Nhận bài đã duyệt để đăng lên fanpage. |

## 2. Ma trận phân quyền

| Chức năng | Guest | User | Moderator | Super Admin |
|---|:-:|:-:|:-:|:-:|
| Đọc / tìm kiếm / lọc kho bài | ✓ | ✓ | ✓ | ✓ |
| Gửi bài, bình luận, thả cảm xúc, báo cáo | – | ✓ | ✓ | ✓ |
| "Bài của tôi": xem trạng thái, rút bài chờ duyệt, ẩn bài của mình, xem lý do từ chối | – | ✓ | ✓ | ✓ |
| Duyệt / từ chối bài (không tự duyệt bài của mình) | – | – | ✓ | ✓ |
| Gắn / đổi chủ đề | – | – | ✓ | ✓ |
| Ẩn bài, ẩn bình luận (xoá mềm) | – | – | ✓ | ✓ |
| Xử lý báo cáo | – | – | ✓ | ✓ |
| Khoá tạm (tối đa 24h) | – | – | ✓ | ✓ |
| Khoá dài hạn / vĩnh viễn, gỡ khoá | – | – | – | ✓ |
| Gửi yêu cầu xem người gửi ẩn danh | – | – | ✓ | – |
| Duyệt yêu cầu xem người gửi; xem trực tiếp người gửi ẩn danh | – | – | – | ✓ |
| Khôi phục bài / bình luận đã bị ẩn | – | – | – | ✓ |
| Quản lý tài khoản Moderator | – | – | – | ✓ |
| Cấu hình hệ thống | – | – | – | ✓ |
| Xem nhật ký thao tác | – | – | – | ✓ |
| Thống kê cơ bản | – | – | ✓ | ✓ |
| Thống kê toàn hệ thống | – | – | – | ✓ |
| Xoá vĩnh viễn | 🔜 chưa quyết (Q-10) ||||
| Xác thực lớp | 🔜 để sau (D-12) ||||
| Chỉnh sửa bài của người khác | 🔜 để sau (D-15) ||||

## 3. Chi tiết quyền theo actor

### Super Admin
- Tạo, khoá, gỡ quyền Moderator (thêm / bỏ email khỏi danh sách).
- Cấu hình: thông tin trường, logo, quy định, danh sách chủ đề, từ khoá cấm / nghi vấn, giới hạn gửi bài.
- Làm được mọi việc của Moderator.
- Xem trực tiếp người gửi ẩn danh (mỗi lần xem đều ghi nhật ký).
- Duyệt / từ chối yêu cầu xem danh tính của Moderator.
- Khôi phục nội dung đã bị ẩn.
- Khoá dài hạn, vĩnh viễn, gỡ khoá.
- Xem nhật ký thao tác và thống kê toàn hệ thống.

### Moderator
- Duyệt, từ chối (kèm lý do) bài trong hàng chờ. Không tự duyệt bài của mình, không sửa bài của người khác.
- Gắn / đổi chủ đề.
- Ẩn bài, ẩn bình luận, xử lý báo cáo.
- Khoá tạm tác giả của một bài / bình luận (tối đa 24h) mà **không cần biết** đó là ai.
- Gửi yêu cầu xem người gửi ẩn danh.
- Xem thống kê cơ bản.
- **Không được:** xem trực tiếp người gửi ẩn danh, quản lý Moderator khác, đổi cấu hình, khôi phục nội dung đã ẩn, khoá dài hạn, xem nhật ký thao tác.

### User
- Gửi bài (có thể kèm ảnh), chọn công khai hoặc ẩn danh.
- Quản lý bài của mình: xem trạng thái, rút bài đang chờ, ẩn bài đã đăng, nhận thông báo và lý do từ chối.
- Đọc, tìm kiếm, lọc kho confession.
- Thả cảm xúc, bình luận (công khai hoặc ẩn danh), báo cáo vi phạm.
- Sửa hồ sơ hiển thị.

### Guest
- Đọc, tìm kiếm, lọc kho confession.
- Muốn gửi bài hoặc tương tác thì đăng nhập Google.

## 4. Xác thực

- Chỉ đăng nhập bằng Google (OAuth 2.0), không đăng ký bằng mật khẩu.
- Không giới hạn tên miền email.
- Lần đầu đăng nhập: role mặc định là `USER`, chuyển đến form hồ sơ hiển thị (BR-PROF).
- Super Admin cấp quyền `MODERATOR` bằng cách thêm email Google. Khi người đó đăng nhập thì nhận role tương ứng.
- `SUPER_ADMIN` được gán sẵn theo email trong cấu hình hệ thống.

## 5. Chế độ đăng bài

Áp dụng cho cả **bài viết** và **bình luận**.

| Chế độ | Người xem thấy | Moderator thấy | Super Admin thấy |
|---|---|---|---|
| **Công khai** (mặc định) | Tên hiển thị và ảnh đại diện | Tên hiển thị và ảnh đại diện | Như Moderator |
| **Ẩn danh** | "Ẩn danh" | "Ẩn danh" (muốn xem phải gửi yêu cầu) | Người gửi (có ghi nhật ký) |

Câu nhắc trên form gửi bài và form bình luận: *"Ẩn danh với mọi người, kể cả người kiểm duyệt. Chỉ quản trị viên cấp cao được xem khi có vi phạm nghiêm trọng."*
