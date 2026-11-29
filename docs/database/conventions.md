# Quy ước dữ liệu

> Trạng thái: ✅ đã chốt. Sơ đồ bảng: [erd.md](erd.md).

| Mục | Quy ước | Quyết định |
|---|---|---|
| ORM | Drizzle; migration sinh bằng drizzle-kit, commit vào repo | D-66, D-70 |
| Khoá chính | UUID v7 cho mọi bảng. Bài có thêm cột `public_number` (mã `#N`) tăng dần, cấp lúc duyệt | D-67, D-50 |
| Danh mục cố định | Lưu mã dạng `text`, danh sách hợp lệ khai báo trong `packages/shared`; không dùng enum của PostgreSQL | D-62 |
| Thời gian | `timestamptz`, lưu UTC, hiển thị giờ Việt Nam | D-70 |
| Xoá | Nội dung: chỉ đổi trạng thái (`HIDDEN`), không có `deleted_at`. Tài khoản: xoá thật các trường cá nhân | D-05, D-63 |
| Số đếm | Cảm xúc, bình luận: đếm lúc đọc, chưa có cột đếm | D-70 |
| Cấu hình | Một bảng cấu hình; mỗi khoá có schema Zod trong `shared`; ngưỡng chống spam nạp ban đầu từ biến môi trường | D-70, D-43 |
| Nhật ký thao tác | Một bảng chung, chỉ thêm; ai, làm gì, loại + mã đối tượng, chi tiết JSON, thời điểm; không lưu IP | D-68 |
| Tìm kiếm | `unaccent` + `pg_trgm`, chỉ mục GIN trigram trên nội dung đã bỏ dấu | D-69 |
| Thông báo | Giữ 90 ngày, cron dọn | D-70 |
| Chuyển trạng thái | Transaction + `SELECT ... FOR UPDATE` | D-48 |
| Tác giả nội dung ẩn danh | Cột `author_id` + 3 lớp chặn: schema Zod cho response, một hàm hiển thị tác giả, test tự động | D-71 |
| Đếm theo thời gian | Giới hạn bài: 24 giờ trượt tính theo `created_at` | D-72 |
| Kết nối | `pg` Pool nhỏ + chuỗi kết nối pooled của Neon (xem lại ở bước 4) | D-73 |
