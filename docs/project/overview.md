# Tổng quan dự án

## Mục tiêu

Website để học sinh một trường THPT gửi confession (công khai hoặc ẩn danh). Bài được thầy cô kiểm duyệt trước khi đăng, sau đó mọi người đọc, thả cảm xúc và bình luận.

Đây là dự án cá nhân. Chủ dự án đồng thời là Super Admin.

## Phạm vi MVP

- Đăng nhập bằng Google, sau lần đầu đăng nhập thì điền hồ sơ hiển thị
- Gửi confession (có thể kèm ảnh), chọn công khai hoặc ẩn danh
- Trang "Bài của tôi": xem trạng thái, rút bài đang chờ, ẩn bài đã đăng, xem lý do bị từ chối
- Thông báo khi bài được duyệt hoặc bị từ chối
- Hàng chờ kiểm duyệt: duyệt, từ chối kèm lý do, gắn chủ đề
- Đọc, tìm kiếm, lọc kho confession theo chủ đề
- Cảm xúc, bình luận (có tuỳ chọn ẩn danh), báo cáo vi phạm
- Ẩn bài / bình luận (xoá mềm) có bước xác nhận
- Yêu cầu xem danh tính người gửi ẩn danh (Moderator gửi, Super Admin duyệt)
- Khoá tương tác: Moderator khoá tạm, Super Admin khoá dài hạn
- Quản lý Moderator, cấu hình hệ thống, nhật ký thao tác, thống kê
- Yêu cầu xoá tài khoản (người dùng gửi, Super Admin thực hiện)

## Để sau (🔜)

- Xác thực lớp: người dùng gửi thông tin, Super Admin xác nhận, sau đó được gắn tag lớp và mở khoá thêm quyền (chi tiết tính sau)
- Đăng bài đã duyệt lên Facebook Page
- Hẹn giờ đăng bài
- AI hỗ trợ kiểm duyệt (gắn chủ đề, cảnh báo nội dung xấu)
- Moderator chỉnh sửa bài trong hàng chờ (D-15)
- Người dùng tự xoá tài khoản không cần SA (BR-ACC-02)
- Xoá vĩnh viễn (chưa quyết có làm hay không)

## Lộ trình thiết kế

| Bước | Nội dung | Thư mục | Trạng thái |
|---|---|---|---|
| 1 | Actor, phân quyền, quy tắc nghiệp vụ | requirements/ | ✅ Xong |
| 2 | Vòng đời bài viết, bình luận; use case | sequences/, use-cases/ | ✅ Xong (đặc tả chi tiết từng UC viết dần khi làm spec) |
| 3 | Mô hình dữ liệu | database/ | ✅ Xong |
| 4 | Kiến trúc và chọn công nghệ | architecture/ | ✅ Xong |
| 5 | Đặc tả API | api/ | ✅ Xong |
| 6 | Màn hình và luồng UI | ui/ | Tiếp theo |
| 7 | Kế hoạch kiểm thử | testing/ | |
| 8 | Bắt đầu code | backend/, frontend/ | |
