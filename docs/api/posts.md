# API: Bài viết (công khai)

> Trạng thái: ✅ đã chốt.
> Quy ước chung: [README.md](README.md). Endpoint của tác giả (`/me/posts/*`) ở `me.md`; của quản trị ở `moderation.md`.

## Đối tượng dùng chung

### `PublicPost`

Trả về ở mọi endpoint công khai. **Không có** `authorId`, `status`, trường kiểm duyệt (D-71, D-85).

```json
{
  "id": "0193a1b2-…",
  "number": 1234,
  "content": "…",
  "author": { "type": "ANONYMOUS" },
  "topic": { "id": "…", "name": "Tâm sự", "slug": "tam-su" },
  "images": [{ "url": "https://…/a.webp", "width": 1536, "height": 2048 }],
  "reactions": { "counts": { "LIKE": 12, "LOVE": 3 }, "total": 15, "mine": "LIKE" },
  "commentCount": 8,
  "publishedAt": "2026-11-29T08:30:00.000Z"
}
```

### `PublicAuthor`

Mọi chỗ hiện tác giả đều dùng **một hàm duy nhất** để dựng đối tượng này (D-71 lớp 2):

| Trường hợp | Giá trị |
|---|---|
| Nội dung ẩn danh | `{ "type": "ANONYMOUS" }` |
| Tài khoản đã xoá | `{ "type": "DELETED" }` |
| Công khai | `{ "type": "USER", "id": "…", "displayName": "Lan", "avatarUrl": "…" }` |

- `reactions.mine` là `null` khi chưa đăng nhập hoặc chưa thả.
- `commentCount` chỉ đếm bình luận đang hiện.

---

### GET /posts

| | |
|---|---|
| Mục đích | Kho bài: danh sách, tìm kiếm, lọc theo chủ đề |
| Quyền | Công khai |
| Use case | UC-01 |
| Quy tắc | D-69, D-83 |
| Ghi nhật ký | Không |

**Query**

| Tham số | Kiểu | Bắt buộc | Ràng buộc |
|---|---|---|---|
| `q` | string | | 2–100 ký tự sau khi cắt khoảng trắng |
| `topic` | string | | `slug` của chủ đề đang bật |
| `cursor` | string | | Lấy từ `meta.nextCursor` lần trước |
| `limit` | int | | 1–50, mặc định 20 |

**Response 200**

```json
{ "data": [ /* PublicPost */ ], "meta": { "nextCursor": "…" } }
```

**Xử lý**

1. Chỉ lấy bài `PUBLISHED`.
2. Có `q`: bỏ dấu + chữ thường rồi so với `search_text` bằng trigram (`pg_trgm`), sắp theo độ giống nhau rồi tới `published_at`. Không có `q`: sắp theo `published_at` giảm dần.
3. Cursor mã hoá (`published_at`, `id`) của bài cuối trang để trang sau không lặp / sót khi có bài mới.

**Dữ liệu**: `posts`, `post_images`, `topics`, `post_reactions`, `comments` (đếm).

---

### GET /posts/{number}

| | |
|---|---|
| Mục đích | Xem một bài đã đăng (link chia sẻ `/bai/{number}`) |
| Quyền | Công khai |
| Use case | UC-02 |
| Quy tắc | D-86 |
| Ghi nhật ký | Không |

**Response 200**: `{ "data": PublicPost }`

**Lỗi riêng**

| HTTP | `error.code` | Khi nào |
|---|---|---|
| 404 | `NOT_FOUND` | Không có bài số này, **hoặc** bài không ở `PUBLISHED` (bị ẩn trả 404 giống như không tồn tại) |

---

### POST /posts

| | |
|---|---|
| Mục đích | Gửi bài mới vào hàng chờ |
| Quyền | `post.create` |
| Use case | UC-07, UC-08 (gửi lại) |
| Quy tắc | BR-ANON-01, BR-POST-03 → 05, BR-BLOCK-02, 06, D-72, BR-MEDIA, BR-OWN-07, BR-PROF-01, 06 |
| Ghi nhật ký | Có: `POST_SUBMITTED` |

**Request**

| Trường | Kiểu | Bắt buộc | Ràng buộc |
|---|---|---|---|
| `content` | string | ✓ | 10–5000 ký tự sau khi cắt khoảng trắng (BR-POST-03) |
| `isAnonymous` | boolean | ✓ | |
| `topicId` | uuid | | Chủ đề đang bật; không bắt buộc (BR-POST-04) |
| `imageIds` | uuid[] | | Tối đa 4; ảnh do chính người này tải lên, chưa gắn bài, tải lên trong 24 giờ qua. Thứ tự trong mảng là thứ tự hiển thị |
| `resubmittedFromId` | uuid | | Bài của chính người này, đang `REJECTED` (D-52) |

```json
{
  "content": "…",
  "isAnonymous": true,
  "topicId": null,
  "imageIds": ["0193…", "0193…"]
}
```

**Response 201**

```json
{ "data": { "id": "0193…", "status": "PENDING", "createdAt": "2026-11-29T08:30:00.000Z" } }
```

**Lỗi riêng**

| HTTP | `error.code` | Khi nào |
|---|---|---|
| 403 | `PROFILE_INCOMPLETE` | Chưa qua form hồ sơ lần đầu |
| 403 | `RENAME_REQUIRED` | Bị yêu cầu đổi tên mà chưa đổi |
| 403 | `ACCOUNT_BLOCKED` | Đang bị khoá; `details`: `{ "until": "…" \| null, "reason": "…" }` |
| 429 | `RATE_LIMITED` | Vượt giới hạn số lần gửi trong 24 giờ trượt; `details.retryAt` = lúc gửi tiếp được |
| 422 | `BANNED_KEYWORD` | Chứa từ cấm (BR-POST-05). `details` **không** trả lại từ bị cấm, để không lộ danh sách từ khoá (D-43) |
| 400 | `INVALID_IMAGE_REF` | Ảnh không tồn tại, không phải của người gửi, đã gắn bài khác hoặc quá 24 giờ |
| 400 | `INVALID_RESUBMIT` | `resubmittedFromId` không phải bài bị từ chối của chính người gửi |

**Xử lý** (một transaction)

1. Kiểm tra hồ sơ, yêu cầu đổi tên, trạng thái khoá (cùng lúc với kiểm tra phiên, D-79).
2. **Khoá dòng `users` của người gửi** (`SELECT … FOR UPDATE`), rồi đếm số bài người này gửi trong 24 giờ qua, **kể cả bài đã rút** (BR-BLOCK-06). Khoá dòng để hai lần bấm gửi cùng lúc không lọt quá giới hạn.
3. Kiểm tra từ khoá trên nội dung đã bỏ dấu: có từ cấm → `BANNED_KEYWORD`; có từ nghi vấn → vẫn tạo bài, ghi lại danh sách vị trí để tô sáng trong hàng chờ (BR-POST-05).
4. Tạo `posts` (`status = PENDING`, ghi `search_text`), gắn ảnh: đặt `post_id`, `position`, `attached_at`.
5. Ghi nhật ký, phát sự kiện `post.submitted` (D-62).

**Dữ liệu**: `posts`, `post_images`, `users`, `blocks`, `settings` (ngưỡng), `audit_logs`.
