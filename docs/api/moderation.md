# API: Kiểm duyệt bài và bình luận

> Trạng thái: ✅ đã chốt.
> Quy ước chung: [README.md](README.md). Vòng đời: [post-lifecycle.md](../sequences/post-lifecycle.md), [comment-lifecycle.md](../sequences/comment-lifecycle.md).

## Quy tắc chung cho mọi endpoint chuyển trạng thái

1. **Một transaction**, khoá dòng nội dung bằng `SELECT … FOR UPDATE`, kiểm tra lại trạng thái hiện tại rồi mới cập nhật (D-48). Trạng thái không khớp → `409 ALREADY_PROCESSED`, `details.currentStatus`.
2. Kiểm tra theo đối tượng: **không xử lý nội dung của chính mình** → `403 SELF_APPROVAL` (BR-OWN-05, áp dụng cả bình luận, D-99).
3. Ghi `audit_logs`, phát sự kiện nghiệp vụ (D-62). Module thông báo nghe sự kiện để báo cho tác giả (BR-NOTI-01).
4. **Chuỗi xác nhận** (ẩn nội dung): so sánh sau khi chuẩn hoá Unicode (NFC), cắt khoảng trắng, **không phân biệt hoa thường**. Sai → `400 CONFIRMATION_MISMATCH`. Lý do: gõ tiếng Việt trên các bộ gõ khác nhau ra chuỗi khác nhau dù nhìn giống hệt.
5. **Lý do** (`reasonCode`) lấy từ danh mục trong `packages/shared` (BR-MOD-04). `OTHER` thì bắt buộc `note`.

## Đối tượng dùng chung

### `AdminAuthor`

Giống `PublicAuthor` ([posts.md](posts.md#publicauthor)), thêm cờ khoá. **Nội dung ẩn danh vẫn không có tên hay mã người dùng** (D-04).

| Trường hợp | Giá trị |
|---|---|
| Ẩn danh | `{ "type": "ANONYMOUS", "isBlocked": true, "isSelf": false }` |
| Công khai | `{ "type": "USER", "id": "…", "displayName": "Lan", "avatarUrl": "…", "isBlocked": false, "isSelf": false }` |
| Đã xoá | `{ "type": "DELETED" }` |

- `isBlocked`: nhãn "Người gửi đang bị khoá", không kèm tên (D-56).
- `isSelf`: nội dung do **chính người đang xem** viết, để giao diện ẩn nút duyệt. Chỉ cho người đó biết điều họ vốn đã biết.

### `AdminPost`

`PublicPost` + các trường: `status`, `author: AdminAuthor`, `suspiciousTerms` (vị trí từ nghi vấn để tô sáng, BR-POST-05), `isResubmission`, `createdAt`, `reviewedAt`, `rejectReasonCode`, `hidden` (`{ by: "AUTHOR" | "MODERATION", reasonCode, note, at }` hoặc `null`), `openReportCount`. `number` là `null` khi chưa duyệt.

---

## Bài viết

### GET /admin/posts/queue

| | |
|---|---|
| Quyền | `post.review` |
| Use case | UC-14 |
| Quy tắc | BR-MOD-01, BR-MOD-03, D-56, D-83 |

Query: `cursor`, `limit`. Chỉ bài `PENDING`, **cũ nhất trước**. Mỗi mục là `AdminPost` kèm `waitingSince`.

### GET /admin/posts/{id}

Quyền `post.review`. Xem một bài ở **mọi trạng thái** (để xử lý báo cáo, xem bài đã ẩn). Trả `AdminPost`.

### POST /admin/posts/{id}/approve

| | |
|---|---|
| Quyền | `post.review` |
| Use case | UC-14 |
| Quy tắc | BR-OWN-05, BR-POST-01, 04, D-48, D-75 |
| Ghi nhật ký | `POST_APPROVED` |

Request: `{ "topicId": "…" }` (không bắt buộc; đổi chủ đề ngay lúc duyệt).

Xử lý:
1. Khoá bài, phải đang `PENDING`, không phải bài của mình.
2. Khoá dòng `counters.post_public_number`, lấy số tiếp theo, tăng bộ đếm (không nhảy số, D-75).
3. Đặt `status = PUBLISHED`, `public_number`, `published_at`, `reviewed_by`, `reviewed_at`.
4. Sự kiện `post.published` → thông báo cho tác giả.

Response 200: `{ "data": AdminPost }`.

### POST /admin/posts/{id}/reject

| | |
|---|---|
| Quyền | `post.review` |
| Quy tắc | BR-OWN-04, 05, BR-OWN-07 |
| Ghi nhật ký | `POST_REJECTED` |

Request: `{ "reasonCode": "…", "note": "…" }`. Bài phải `PENDING`. Tác giả nhận thông báo kèm lý do, thấy nút "Gửi lại".

### PATCH /admin/posts/{id}/topic

Quyền `post.review`. Request `{ "topicId": "…" | null }`. Bài `PENDING` hoặc `PUBLISHED`. Ghi nhật ký `POST_TOPIC_CHANGED`.

### POST /admin/posts/{id}/hide

| | |
|---|---|
| Quyền | `content.hide` |
| Use case | UC-16 |
| Quy tắc | BR-HIDE-02 → 06, D-35, D-47 |
| Ghi nhật ký | `POST_HIDDEN` |

Request: `{ "confirmation": "#1234", "reasonCode": "…", "note": "…" }`.

- Bài phải `PUBLISHED` (bài đang chờ thì dùng `reject`).
- `confirmation` phải bằng `#` + mã bài.
- Đặt `hidden_by_type = MODERATION` và các trường lý do. **Không** đổi trạng thái bình luận (D-47).
- Các báo cáo đang mở trên bài tự đóng.

### POST /admin/posts/{id}/restore

| | |
|---|---|
| Quyền | `content.restore` |
| Use case | UC-24 |
| Quy tắc | BR-HIDE-05, BR-OWN-08 |
| Ghi nhật ký | `POST_RESTORED` |

Bài `HIDDEN` (cả do tác giả tự ẩn lẫn do kiểm duyệt) → `PUBLISHED`, giữ nguyên mã `#N`. Bình luận tự hiện lại theo trạng thái riêng của chúng.

---

## Bình luận

### GET /admin/comments/queue

| | |
|---|---|
| Quyền | `comment.review` |
| Use case | UC-15, UC-17 |
| Quy tắc | BR-CMT-02 → 04 |

Query: `kind` = `PENDING` (chờ duyệt) hoặc `AUTO_HIDDEN` (tự ẩn do báo cáo), `cursor`, `limit`. Cũ nhất trước.

Mỗi mục: nội dung, `author: AdminAuthor`, `pendingReasonCode` (từ nghi vấn / tài khoản mới / từng bị khoá), `suspiciousTerms`, số báo cáo theo lý do, và **ngữ cảnh**: mã bài, trích đoạn bài, bình luận đang được trả lời.

### GET /admin/comments/{id}

Quyền `comment.review`. Xem một bình luận ở mọi trạng thái, kèm bài chứa nó (kể cả bài đã ẩn) và bình luận cha.

### POST /admin/comments/{id}/approve

| | |
|---|---|
| Quyền | `comment.review` |
| Quy tắc | BR-CMT-02 → 04 |
| Ghi nhật ký | `COMMENT_APPROVED` |

`PENDING` → `VISIBLE`, hoặc `AUTO_HIDDEN` → `VISIBLE` (giữ lại sau khi xem báo cáo). Trường hợp sau: các báo cáo đang mở trên bình luận **tự đóng** với kết quả "giữ lại".

### POST /admin/comments/{id}/reject

Quyền `comment.review`. `PENDING` → `REJECTED`, request `{ "reasonCode", "note" }`. Ghi nhật ký `COMMENT_REJECTED`; báo người viết.

### POST /admin/comments/{id}/hide

| | |
|---|---|
| Quyền | `content.hide` |
| Quy tắc | BR-HIDE-02 → 04, D-35, D-55 |
| Ghi nhật ký | `COMMENT_HIDDEN` |

Request: `{ "confirmation": "XÁC NHẬN", "reasonCode", "note" }`. Từ `VISIBLE` hoặc `AUTO_HIDDEN` → `HIDDEN` (`hidden_by_type = MODERATION`). Báo cáo đang mở tự đóng với kết quả "đã ẩn".

### POST /admin/comments/{id}/restore

Quyền `content.restore`. `HIDDEN` → `VISIBLE`. Ghi nhật ký `COMMENT_RESTORED`.

