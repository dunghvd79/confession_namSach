# API: quy ước chung

> Trạng thái: ✅ đã chốt (D-83 → D-88).
> Viết **một lần** ở đây; các file tài nguyên chỉ dẫn link về, không chép lại (D-23).
> Danh mục endpoint: [endpoints.md](endpoints.md). Mẫu viết endpoint: [_template.md](_template.md).

## 1. Cơ bản

| Mục | Quy ước | Nguồn |
|---|---|---|
| Base URL | `/api/v1` (trình duyệt gọi qua tên miền frontend, Next.js chuyển tiếp) | D-38, D-62 |
| Định dạng | JSON, UTF-8. Riêng tải ảnh dùng `multipart/form-data` | D-82 |
| Tên trường JSON | `camelCase` (cột DB là `snake_case`) | |
| Thời gian | Chuỗi ISO 8601 UTC, ví dụ `2026-11-29T08:30:00.000Z`. Frontend đổi sang giờ VN | D-70 |
| Mã định danh | UUID v7 dạng chuỗi. Bài đã đăng có thêm `number` (mã `#N`) | D-67 |
| Danh mục | Gửi / nhận bằng mã chữ in hoa: `"LIKE"`, `"SPAM"`, `"PENDING"` | D-62 |
| Kiểm tra dữ liệu | Request và response đều đi qua schema Zod trong `packages/shared`. Response chỉ chứa trường có trong schema | D-26, D-71 |

## 2. Xác thực và bảo mật

| Mục | Quy ước | Nguồn |
|---|---|---|
| Đăng nhập | Cookie phiên `HttpOnly`, trình duyệt tự gửi; không có header `Authorization` | D-79 |
| Chống CSRF | Mọi request `POST` / `PUT` / `PATCH` / `DELETE` phải có header `Origin` trùng tên miền frontend | D-79 |
| Phân quyền | Mỗi endpoint ghi rõ **quyền** cần có (ví dụ `post.approve`), không ghi tên role | D-62 |
| Endpoint nội bộ | `/api/v1/internal/*` chỉ cho cron, cần header `X-Cron-Secret` | D-81 |

## 3. Cấu trúc response ✅ D-87

**Thành công**: HTTP 2xx

```json
{ "data": { } }
```

Danh sách có thêm `meta`:

```json
{ "data": [ ], "meta": { "nextCursor": "…" } }
```

**Lỗi**: HTTP 4xx / 5xx

```json
{
  "error": {
    "code": "ALREADY_PROCESSED",
    "message": "Nội dung đã được người khác xử lý",
    "fields": [{ "path": "content", "code": "TOO_LONG", "message": "Tối đa 5000 ký tự" }],
    "details": { }
  }
}
```

- `code`: mã lỗi cố định cho frontend rẽ nhánh. Danh sách mã khai báo trong `packages/shared`.
- `message`: câu tiếng Việt mặc định, frontend có thể thay bằng câu riêng.
- `fields`: chỉ có khi lỗi kiểm tra dữ liệu (400).
- `details`: thông tin thêm theo từng mã, ví dụ thời điểm hết khoá.

## 3b. Xử lý lỗi tập trung ✅ D-88

| Phía | Cách làm |
|---|---|
| `packages/shared` | Danh mục mã lỗi: mã chữ, mã HTTP, câu tiếng Việt mặc định. Hai phía dùng chung |
| Backend | Code nghiệp vụ chỉ ném `AppError('<CODE>')`. Một **bộ lọc lỗi toàn cục** của NestJS đổi mọi lỗi sang cấu trúc ở mục 3: lỗi Zod → `VALIDATION_FAILED` + `fields`; lỗi trùng khoá duy nhất của DB → mã nghiệp vụ tương ứng; lỗi không lường trước → `INTERNAL_ERROR`, câu chung chung, **không** trả chi tiết kỹ thuật |
| Frontend | Mọi lời gọi API qua **một hàm duy nhất**, xử lý lỗi chung tại đó: `UNAUTHENTICATED` → đăng nhập; `ACCOUNT_BLOCKED` → thanh thông báo khoá; `RATE_LIMITED` → báo giờ gửi tiếp; `PROFILE_INCOMPLETE` / `RENAME_REQUIRED` → chuyển tới form hồ sơ. Màn hình chỉ xử lý lỗi riêng của nó |
| Log | Không ghi nội dung bài / bình luận, danh tính, email, cookie (hiến pháp II) |

## 4. Mã HTTP

| Mã | Khi nào | Ví dụ `error.code` |
|---|---|---|
| 200 | Thành công | |
| 201 | Tạo mới | |
| 204 | Thành công, không có nội dung | Đăng xuất, bỏ cảm xúc |
| 400 | Dữ liệu sai | `VALIDATION_FAILED`, `CONFIRMATION_MISMATCH` (gõ sai chuỗi xác nhận) |
| 401 | Chưa đăng nhập / phiên hết hạn | `UNAUTHENTICATED` |
| 403 | Không có quyền, hoặc bị chặn | `FORBIDDEN`, `ACCOUNT_BLOCKED`, `PROFILE_INCOMPLETE`, `RENAME_REQUIRED`, `SELF_APPROVAL` |
| 404 | Không có, **hoặc không được phép biết là có** | `NOT_FOUND` |
| 409 | Trạng thái không cho phép | `ALREADY_PROCESSED`, `INVALID_TRANSITION`, `REQUEST_EXPIRED` |
| 413 | File quá lớn | `FILE_TOO_LARGE` |
| 422 | Nội dung bị bộ lọc chặn | `BANNED_KEYWORD` |
| 429 | Vượt giới hạn tần suất | `RATE_LIMITED`, kèm `details.retryAt` (D-72) |
| 500 | Lỗi hệ thống | `INTERNAL_ERROR` |

**Quy tắc 404 thay cho 403**: khi chính việc *nội dung có tồn tại* đã là thông tin nhạy cảm (bài đang chờ duyệt của người khác, bài bị ẩn), trả 404 thay vì 403, để không ai dò được.

## 5. Phân trang ✅ D-83

| Kiểu | Dùng cho | Tham số |
|---|---|---|
| **Cursor** | Danh sách thay đổi liên tục: kho bài, bình luận, thông báo, hàng chờ | `?cursor=…&limit=20` (tối đa 50); response có `meta.nextCursor` (`null` = hết) |
| **Trang** | Bảng quản trị cần nhảy trang: nhật ký, người dùng, lượt khoá | `?page=1&limit=20` (tối đa 100); response có `meta.page`, `meta.total`, `meta.totalPages` |

Lý do dùng cursor cho kho bài: có bài mới đăng liên tục, phân trang kiểu "trang 2" sẽ lặp hoặc sót bài khi người dùng cuộn.

## 6. Chuyển trạng thái ✅ D-84

Mỗi chuyển trạng thái là **một endpoint hành động** riêng, không dùng `PATCH { status }`:

```
POST /api/v1/admin/posts/{id}/approve
POST /api/v1/admin/posts/{id}/reject   { "reasonCode": "…", "note": "…" }
POST /api/v1/admin/posts/{id}/hide     { "confirmation": "#1234", "reasonCode": "…" }
```

Lý do: mỗi chuyển trạng thái có quyền riêng, trường bắt buộc riêng (lý do, chuỗi xác nhận) và khớp một dòng trong bảng vòng đời (D-62).

## 7. Không gian `/admin` ✅ D-85

Endpoint cho Moderator và SA nằm dưới `/api/v1/admin/*`, có **schema response riêng**. Endpoint công khai và endpoint quản trị không dùng chung schema, nên trường chỉ dành cho quản trị không thể lọt ra API công khai (D-71 lớp 1).

## 8. Đường dẫn bài viết ✅ D-86

| Ai | Đường dẫn | Mã dùng |
|---|---|---|
| Mọi người, bài đã đăng | `GET /api/v1/posts/{number}` | Mã `#N`, khớp với link chia sẻ dạng `/bai/1234` |
| Tác giả, quản trị | `/api/v1/me/posts/{id}`, `/api/v1/admin/posts/{id}` | UUID (bài chưa duyệt chưa có `#N`) |

## Tiến độ viết chi tiết

| File | Trạng thái |
|---|---|
| [posts.md](posts.md) | ✅ |
| [uploads.md](uploads.md) | ✅ |
| [moderation.md](moderation.md) | ✅ |
| [comments.md](comments.md) | ✅ |
| [reactions.md](reactions.md) | ✅ |
| [notifications.md](notifications.md) | ✅ |
| [auth.md](auth.md) | ✅ |
| [me.md](me.md) | ✅ |
| [reports.md](reports.md) | ✅ |
| [identity-requests.md](identity-requests.md) | ✅ |
| [blocks.md](blocks.md) | ✅ |
| [admin.md](admin.md) | ✅ |
| [config.md](config.md) | ✅ |
| [audit-logs.md](audit-logs.md) | ✅ |
| [internal.md](internal.md) | ✅ |
