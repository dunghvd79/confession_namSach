# Use cases

> Trạng thái: ✅ danh mục đã chốt (D-59). UC-30, UC-32 chờ chốt Q-42 → Q-46.
> Danh mục này là nền cho các spec tính năng (`specs/`). Đặc tả chi tiết từng use case viết dần theo [mẫu](#mẫu-đặc-tả-use-case), mỗi nhóm một file.

## Danh mục

### Guest (và mọi người dùng)

| Mã | Use case | Module | Quy tắc chính |
|---|---|---|---|
| UC-01 | Xem kho bài: danh sách, tìm kiếm, lọc theo chủ đề | posts | |
| UC-02 | Xem chi tiết bài và bình luận | posts, comments | D-47, BR-CMT-06, 08 |
| UC-03 | Xem nội quy và số liệu minh bạch (số lần xem danh tính mỗi tháng) | admin | BR-ANON-10 |
| UC-04 | Đăng nhập / đăng xuất bằng Google | auth | D-01, D-38 |

### User

| Mã | Use case | Module | Quy tắc chính |
|---|---|---|---|
| UC-05 | Hoàn tất hồ sơ lần đầu (tên, ảnh, đồng ý nội quy) | users | BR-PROF-01..08 |
| UC-06 | Sửa hồ sơ (đổi tên 1 lần / 30 ngày, ảnh, trường tuỳ chọn) | users | BR-PROF-05, 09 |
| UC-07 | Gửi bài (công khai / ẩn danh, kèm ảnh) | posts, media | BR-ANON-01, BR-MEDIA, BR-BLOCK-06 |
| UC-08 | Quản lý "Bài của tôi": xem trạng thái và lý do, rút bài, tự ẩn, gửi lại | users, posts | BR-OWN |
| UC-09 | Bình luận / trả lời (công khai / ẩn danh) | comments | BR-CMT |
| UC-10 | Tự ẩn bình luận của mình | comments | BR-CMT-07, 08 |
| UC-11 | Thả cảm xúc trên bài / bình luận | reactions | BR-REACT |
| UC-12 | Báo cáo bài / bình luận vi phạm | reports | BR-REP, BR-CMT-04 |
| UC-13 | Xem thông báo (chỉ trong web) | notifications | BR-OWN-04, BR-NOTI-01 |
| UC-32 | Gửi yêu cầu xoá tài khoản | users | D-34, [luồng](../sequences/account-deletion.md) |

### Moderator

| Mã | Use case | Module | Quy tắc chính |
|---|---|---|---|
| UC-14 | Duyệt / từ chối bài trong hàng chờ, gắn chủ đề | moderation | BR-MOD, BR-OWN-05, BR-POST-01 |
| UC-15 | Duyệt / từ chối bình luận trong hàng chờ | moderation | BR-CMT-02, 03 |
| UC-16 | Ẩn bài / bình luận | moderation | BR-HIDE |
| UC-17 | Xử lý báo cáo (gồm bình luận tự ẩn do báo cáo) | reports, moderation | BR-CMT-04 |
| UC-18 | Khoá tạm tác giả của một nội dung | blocks | BR-BLOCK, BR-ANON-08, 14 |
| UC-19 | Gửi / huỷ yêu cầu xem danh tính; xem danh tính khi được duyệt | moderation | BR-ANON, [vòng đời](../sequences/identity-request-lifecycle.md) |
| UC-20 | Yêu cầu người dùng đổi tên hiển thị | users | BR-PROF-06 |
| UC-21 | Xem thống kê cơ bản | admin | |

### Super Admin

| Mã | Use case | Module | Quy tắc chính |
|---|---|---|---|
| UC-22 | Duyệt / từ chối yêu cầu xem danh tính | moderation | BR-ANON-04 |
| UC-23 | Xem trực tiếp danh tính người gửi ẩn danh | moderation | BR-ANON-04, 07 |
| UC-24 | Khôi phục nội dung đã ẩn | moderation | BR-HIDE-05 |
| UC-25 | Khoá dài hạn / vĩnh viễn, gỡ khoá | blocks | BR-BLOCK-01, 03 |
| UC-26 | Quản lý Moderator (thêm / bỏ email) | admin | D-01 |
| UC-27 | Cấu hình hệ thống: thông tin trường, nội quy, chủ đề, từ khoá, ngưỡng chống spam | admin | D-36, D-43 |
| UC-28 | Xem nhật ký thao tác | admin | |
| UC-29 | Xem thống kê toàn hệ thống | admin | |
| UC-30 | Xử lý yêu cầu xoá tài khoản | users | D-34, [luồng](../sequences/account-deletion.md) |

### Hệ thống

| Mã | Use case | Module | Quy tắc chính |
|---|---|---|---|
| UC-31 | Gửi email khẩn và nhắc lại yêu cầu xem danh tính | notifications | BR-ANON-09, 12 |

## Mẫu đặc tả use case

```markdown
### UC-xx: <Tên>

- **Actor:** ...
- **Module:** ...
- **Điều kiện trước:** ...
- **Luồng chính:**
  1. ...
- **Luồng phụ / lỗi:**
  - 2a. ...
- **Kết quả:** ...
- **Quy tắc:** BR-..., D-...
- **Nhật ký:** thao tác nào được ghi
```

Thiết kế để danh mục này thay đổi được về sau: [extensibility.md](../architecture/extensibility.md).
