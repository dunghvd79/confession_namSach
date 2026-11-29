# Kiến trúc tổng thể

> Trạng thái: ✅ đã chốt (D-79 → D-82).
> Ráp từ: D-21, D-27, D-28, D-29, D-38, D-44, D-66, D-73. Số liệu nhà cung cấp tra ngày 29/11/2026.

## Sơ đồ

```mermaid
flowchart LR
    B[Trình duyệt] -->|HTTPS, một tên miền| FE[Vercel project 1<br/>Next.js<br/>trang người dùng + /admin]
    FE -->|rewrite /api/*| BE[Vercel project 2<br/>NestJS serverless]
    BE -->|pg Pool, chuỗi pooled| DB[(Neon PostgreSQL)]
    BE -->|S3 API| R2[(Cloudflare R2<br/>ảnh)]
    BE -->|API| RS[Resend<br/>email khẩn cho SA]
    BE -->|OAuth| G[Google]
    CR[Cron bên ngoài] -->|POST + khoá bí mật| BE
    B -->|tải ảnh đã xử lý| R2
```

- **Hai project Vercel trong cùng monorepo**: `apps/frontend` và `apps/backend`. Trình duyệt chỉ nói chuyện với tên miền của frontend; Next.js chuyển tiếp `/api/*` sang backend ở phía server (D-38). Cookie vì vậy là cookie cùng tên miền, không cần CORS.
- **Ảnh hiển thị** tải thẳng từ R2 qua URL công khai, không đi qua function.

## Giới hạn của nền tảng ảnh hưởng thiết kế

| Giới hạn | Giá trị | Ảnh hưởng |
|---|---|---|
| Kích thước request / response của Vercel Function | **4,5 MB**, không có cấu hình nào nâng lên được | **Ảnh gốc 5 MB không gửi qua function được** → Q-60 |
| Thời gian chạy tối đa (Hobby) | 300 giây | Đủ cho mọi request |
| Pooler của Neon | PgBouncer chế độ transaction | Transaction + `FOR UPDATE` dùng được, miễn là toàn bộ chạy trên **một** client lấy từ pool. **Không** dùng được: `SET` cấp phiên, `LISTEN/NOTIFY`, advisory lock cấp phiên |
| Migration | Phải dùng chuỗi kết nối **trực tiếp** (không pooled) | Hai biến môi trường: `DATABASE_URL` (pooled) và `DATABASE_URL_DIRECT` |

## 1. Luồng tải ảnh ✅ D-82

Xử lý ở trình duyệt trước, server xử lý lại lần nữa.

```mermaid
sequenceDiagram
    actor U as Người dùng
    participant W as Trình duyệt
    participant BE as NestJS
    participant R2 as R2
    U->>W: Chọn ảnh (kiểm tra jpg/png/webp, ảnh gốc ≤ 15MB)
    W->>W: Thu nhỏ còn ≤ ~4MP, chuyển webp ~85% (vẽ lại nên mất EXIF)
    loop Mỗi ảnh, một request
        W->>BE: POST /api/v1/media (ảnh đã xử lý, ~0,4–1,5 MB)
        BE->>BE: Kiểm tra định dạng thật, kích thước; xử lý lại bằng sharp: xoay theo EXIF rồi xoá metadata, sRGB, ≤ ~4MP, webp ~90%
        BE->>R2: Lưu
        BE-->>W: Mã ảnh tạm
    end
    W->>BE: POST /api/v1/posts (nội dung + các mã ảnh)
```

- Server **không tin** trình duyệt: luôn xử lý lại bằng `sharp`, nên ảnh gửi thẳng lên (bỏ qua bước ở trình duyệt) vẫn bị xoá EXIF.
- Ảnh tải lên nhưng không gắn vào bài nào trong 24 giờ thì cron dọn.
- Giới hạn **≤ 15MB** áp dụng cho ảnh gốc người dùng chọn; file thật sự gửi lên server luôn nhỏ hơn 4,5 MB.
- Giới hạn theo **số điểm ảnh** (~4MP) chứ không theo cạnh dài, để ảnh chụp màn hình dài (1080×2400) giữ nguyên kích thước, chữ vẫn đọc được.
- **Phải xoay ảnh theo EXIF trước khi xoá EXIF**, nếu không ảnh chụp dọc sẽ bị nằm ngang.

## 2. Phiên đăng nhập ✅ D-79

| Mục | Đề xuất |
|---|---|
| Đăng nhập | NestJS làm OAuth với Google (có `state` + PKCE). Callback nằm dưới `/api/auth/...` của tên miền frontend |
| Cookie | Một **mã phiên** ngẫu nhiên (không phải JWT, không có cặp access / refresh token), `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/` |
| Lưu phiên | Bảng `sessions` lưu **bản băm** của chuỗi; lộ database cũng không dùng lại được cookie |
| Thời hạn | **30 ngày trượt**: mỗi lần dùng mà phiên đã cũ hơn 1 ngày thì gia hạn thêm 30 ngày (ghi DB tối đa một lần / ngày) |
| Role | Đọc từ DB **mỗi request** cùng lúc kiểm tra phiên, nên bỏ quyền Moderator có hiệu lực ngay |
| Huỷ phiên | Đăng xuất: huỷ phiên hiện tại. Xoá tài khoản: huỷ mọi phiên (BR-ACC-01) |
| Chống CSRF | `SameSite=Lax` + backend kiểm tra header `Origin` trùng tên miền frontend với mọi request thay đổi dữ liệu |

## 3. Việc theo lịch ✅ D-81 (cron-job.org)

| Việc | Tần suất | Quy tắc |
|---|---|---|
| Nhắc yêu cầu xem danh tính khẩn quá 1 giờ | 15 phút | BR-ANON-12 |
| Dọn thông báo cũ hơn 90 ngày | 1 ngày | D-70 |
| Dọn phiên hết hạn | 1 ngày | |
| Dọn ảnh tải lên không gắn vào bài | 1 ngày | Q-60 |

Hết hạn yêu cầu (72 giờ, 7 ngày) và hết hạn khoá **không** cần cron: tính lúc đọc.

Bảo vệ endpoint cron:
- Đường dẫn riêng `/api/internal/cron/<việc>`, chỉ nhận `POST`.
- Header chứa khoá bí mật `CRON_SECRET`, so sánh theo thời gian hằng định.
- Mỗi việc **chạy lặp lại không gây hại** (idempotent): cron gọi trùng hay gọi trễ đều an toàn.

## 4. Email ✅ D-80

Chỉ một loại email: báo khẩn và nhắc lại cho Super Admin (BR-NOTI-01). Người nhận luôn là chính chủ tài khoản Resend.

## Biến môi trường

| Biến | Dùng cho |
|---|---|
| `DATABASE_URL`, `DATABASE_URL_DIRECT` | Kết nối pooled cho ứng dụng; trực tiếp cho migration |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Đăng nhập |
| `SUPER_ADMIN_EMAILS` | Gán role SA (D-01) |
| `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET`, `R2_PUBLIC_URL` | Lưu ảnh |
| `RESEND_API_KEY`, `ALERT_EMAIL_TO` | Email khẩn |
| `CRON_SECRET` | Bảo vệ endpoint cron |
| `FRONTEND_ORIGIN` | Kiểm tra `Origin` chống CSRF |
| `INITIAL_*` (ngưỡng chống spam) | Nạp giá trị ban đầu vào bảng `settings` (D-43, D-70) |

