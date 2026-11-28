# Thiết kế để dễ mở rộng

> Trạng thái: ✅ đã chốt (D-62).
> Yêu cầu từ D-59: use case sau này thay đổi thì code vẫn linh hoạt.
> Giới hạn từ hiến pháp nguyên tắc VI (YAGNI): **chỉ làm sẵn chỗ mở rộng cho những thay đổi đã có trong lộ trình**, không đoán trước mọi thứ.

## Những thay đổi đã biết sẽ đến

| Sẽ đến | Nguồn |
|---|---|
| Xác thực lớp, tag lớp, mở khoá quyền | D-12 |
| Đăng bài lên Facebook Page, hẹn giờ đăng, AI hỗ trợ kiểm duyệt | D-13 |
| Moderator chỉnh sửa bài | D-15 |
| Telegram bot báo khẩn | BR-ANON-13 |
| Người dùng tự xoá tài khoản | BR-ACC-02 |
| Thêm / bớt loại cảm xúc, chủ đề, danh mục lý do | D-61, UC-27 |

## Sáu điểm mở rộng

### 1. Danh mục: lưu mã dạng text, không dùng enum của database

- Danh mục **cố định theo phiên bản code** (role, trạng thái, loại cảm xúc, danh mục lý do): khai báo **một lần** trong `packages/shared`. Database lưu mã dạng chuỗi (`'LIKE'`, `'THREAT'`) chứ không dùng kiểu enum của PostgreSQL.
  → Thêm loại cảm xúc hay lý do mới: sửa một danh sách trong `shared`, **không cần migration**.
- Danh mục **vận hành** (chủ đề, từ khoá, ngưỡng, nội quy): lưu trong bảng cấu hình, Super Admin sửa trên giao diện (UC-27).

### 2. Phân quyền: RBAC theo quyền cụ thể + kiểm tra theo đối tượng

Đây là **RBAC** (Role-Based Access Control) đúng nghĩa: người dùng → role → tập quyền. Điểm khác với cách làm "gọn" hay gặp là code kiểm tra **quyền**, không kiểm tra **tên role**. Nhưng RBAC chỉ trả lời được "người này có được làm *loại* việc này không". Nhiều quy tắc của dự án phụ thuộc vào **đối tượng cụ thể**, nên cần thêm lớp kiểm tra thứ hai:

| Lớp | Trả lời câu hỏi | Ví dụ |
|---|---|---|
| RBAC | Role này có quyền `post.approve` không? | Moderator có, User không |
| Kiểm tra theo đối tượng | Với *bài này*, *lúc này*, có được không? | Không duyệt bài của chính mình (BR-OWN-05); chỉ xem danh tính của đúng nội dung đã được duyệt, còn trong 7 ngày (BR-ANON-15); chỉ rút bài của mình khi đang chờ |

Sau này "đã xác thực lớp" là một **thuộc tính** của tài khoản (D-19), không phải role. Phần kiểm tra thuộc tính đó thuộc lớp thứ hai.


- Mỗi thao tác là một quyền cụ thể: `post.approve`, `identity.request`, `user.block.long`...
- Bảng ánh xạ role → danh sách quyền đặt một chỗ trong `packages/shared`. Guard của NestJS kiểm tra **quyền**, không kiểm tra tên role.
  → Sau này có "đã xác thực lớp" mở thêm quyền: thêm một luật vào bảng ánh xạ, không sửa từng endpoint. Frontend dùng chung bảng này để ẩn / hiện nút.

### 3. Vòng đời là dữ liệu

- Mỗi vòng đời (bài, bình luận, yêu cầu xem danh tính) khai báo thành bảng chuyển trạng thái: từ → sang, quyền cần có, điều kiện. Một hàm chung kiểm tra mọi chuyển trạng thái, có khoá dòng (D-48) và ghi nhật ký.
  → Thêm trạng thái mới (ví dụ `SCHEDULED` khi có hẹn giờ đăng): thêm dòng vào bảng, không rải `if` khắp code.

### 4. Sự kiện nghiệp vụ

- Module phát sự kiện khi có việc xảy ra: `post.published`, `post.hidden`, `identity.requested`... Module khác nghe và tự xử lý: thông báo, nhật ký.
- Dùng event emitter có sẵn của NestJS, chạy **trong cùng request** nên vẫn hợp với serverless (D-44).
  → Thêm đăng Facebook hay AI kiểm duyệt: viết module mới nghe sự kiện, **không sửa module posts**.

### 5. Kênh thông báo qua một giao diện chung

- Một interface `NotificationChannel`: hiện có `InAppChannel` (D-60) và `EmailChannel` (chỉ cho báo khẩn).
  → Thêm Telegram: viết `TelegramChannel`, đăng ký vào danh sách kênh.
- Tương tự với lưu ảnh: interface `FileStorage`, hiện cài bằng R2.

### 6. API có phiên bản

- Đường dẫn `/api/v1/...`. Thay đổi phá vỡ tương thích thì làm `/api/v2`, bản cũ chạy song song cho tới khi frontend chuyển xong.

## Không làm sẵn

Những thứ sau **không** chuẩn bị trước vì chưa có trong lộ trình: đa trường (nhiều trường dùng chung hệ thống), đa ngôn ngữ, app di động, tách microservice.
