# API: Bình luận (công khai)

> Trạng thái: ✅ đã chốt.
> Quy ước chung: [README.md](README.md). Vòng đời: [comment-lifecycle.md](../sequences/comment-lifecycle.md). Endpoint quản trị ở [moderation.md](moderation.md).

## Đối tượng `PublicComment`

```json
{
  "id": "0193…",
  "postNumber": 1234,
  "parentId": null,
  "depth": 1,
  "content": "…",
  "placeholder": null,
  "author": { "type": "ANONYMOUS" },
  "isPostAuthor": false,
  "replyTo": { "id": "0193…", "author": { "type": "USER", "id": "…", "displayName": "Minh", "avatarUrl": "…" } },
  "replyCount": 3,
  "reactions": { "counts": { "LIKE": 2 }, "total": 2, "mine": null },
  "createdAt": "2026-11-29T08:30:00.000Z",
  "own": null
}
```

| Trường | Ghi chú | Quy tắc |
|---|---|---|
| `author` | `PublicAuthor`, dựng bằng hàm chung ([posts.md](posts.md#publicauthor)) | D-71 |
| `placeholder` | `null` khi bình thường. `"DELETED"` (tác giả tự ẩn) hoặc `"HIDDEN"` (kiểm duyệt / tự ẩn do báo cáo) khi bình luận không còn hiện nhưng **có trả lời đang hiện**; lúc đó `content`, `author`, `reactions` đều là `null` | D-55 |
| `replyTo` | Bình luận thực sự được trả lời, để hiện @tên; `null` nếu trả lời trực tiếp bình luận cha | D-41, BR-CMT-06 |
| `isPostAuthor` | Nhãn "Tác giả". Luôn `false` khi bài ẩn danh mà bình luận công khai | BR-CMT-10 |
| `replyCount` | Số trả lời trực tiếp **đang hiện** | |
| `own` | Chỉ có khi người xem là người viết: `{ "status": "PENDING" \| "VISIBLE" \| … }`, để hiện nhãn "Đang chờ duyệt" | comment-lifecycle |

---

### GET /posts/{number}/comments

| | |
|---|---|
| Mục đích | Đọc bình luận theo từng tầng, như Facebook ("Xem 3 câu trả lời") |
| Quyền | Công khai |
| Use case | UC-02 |
| Quy tắc | D-41, D-47, D-55, D-83 |

**Query**

| Tham số | Ràng buộc |
|---|---|
| `parentId` | Không có: lấy bình luận cấp 1. Có: lấy trả lời trực tiếp của bình luận đó |
| `cursor`, `limit` | 1–50, mặc định 20 |

**Xử lý**

1. Bài phải `PUBLISHED`, nếu không → `404 NOT_FOUND` (D-47: bài ẩn thì không bình luận nào hiện).
2. Lấy bình luận `VISIBLE`, sắp **cũ nhất trước** để đọc theo mạch hội thoại.
3. Thêm dòng giữ chỗ cho bình luận không hiện nhưng còn trả lời đang hiện (D-55).
4. Người xem đã đăng nhập: thêm bình luận `PENDING` / `AUTO_HIDDEN` / `HIDDEN` **của chính họ**, kèm `own.status`.

---

### POST /posts/{number}/comments

| | |
|---|---|
| Mục đích | Bình luận hoặc trả lời |
| Quyền | `comment.create` |
| Use case | UC-09 |
| Quy tắc | BR-CMT-01 → 06, 09, BR-ANON-01, BR-BLOCK-02, 05, BR-PROF-01, 06 |
| Ghi nhật ký | Không (chỉ ghi khi bình luận vào hàng chờ: `COMMENT_QUEUED`) |

**Request**

| Trường | Kiểu | Bắt buộc | Ràng buộc |
|---|---|---|---|
| `content` | string | ✓ | 1–1000 ký tự sau khi cắt khoảng trắng (BR-CMT-09) |
| `isAnonymous` | boolean | ✓ | |
| `replyToId` | uuid | | Bình luận `VISIBLE` thuộc **cùng bài** |

**Response 201**: `{ "data": PublicComment }` (có `own.status` là `VISIBLE` hoặc `PENDING`).

**Lỗi riêng**

| HTTP | `error.code` | Khi nào |
|---|---|---|
| 404 | `NOT_FOUND` | Bài không `PUBLISHED`, hoặc `replyToId` không hợp lệ |
| 403 | `ACCOUNT_BLOCKED`, `PROFILE_INCOMPLETE`, `RENAME_REQUIRED` | Như `POST /posts` |
| 429 | `RATE_LIMITED` | Vượt số bình luận / phút; `details.retryAt` |
| 422 | `BANNED_KEYWORD` | Chứa từ cấm; không trả lại từ bị cấm |

**Xử lý**

1. Tính cấp: không có `replyToId` → cấp 1. Có → nếu bình luận được trả lời ở cấp < 3 thì làm con của nó; nếu ở cấp 3 thì làm con của **cha nó** (vẫn cấp 3), ghi `reply_to_id` để hiện @tên (D-41).
2. Bộ lọc: từ cấm → chặn. Từ nghi vấn, tài khoản mới, từng bị khoá → `PENDING` + `pending_reason_code` (BR-CMT-02, 03). Còn lại → `VISIBLE`.
3. Sự kiện `comment.created` (khi `VISIBLE`) → module thông báo báo cho tác giả bài, người được trả lời và những người từng bình luận bài (BR-NOTI-02). Bình luận `PENDING` chỉ phát sự kiện khi được duyệt.

---

### POST /comments/{id}/hide

| | |
|---|---|
| Mục đích | Người viết tự ẩn bình luận của mình |
| Quyền | Đã đăng nhập, là người viết |
| Use case | UC-10 |
| Quy tắc | BR-CMT-07, 08, D-54 |
| Ghi nhật ký | `COMMENT_SELF_HIDDEN` |

- Không cần gõ chuỗi xác nhận (chuỗi xác nhận dành cho Moderator, D-06); giao diện hỏi lại một lần.
- Từ `VISIBLE`, `PENDING` hoặc `AUTO_HIDDEN` → `HIDDEN`, `hidden_by_type = AUTHOR`.
- Người đang bị khoá vẫn làm được.
- Không phải người viết → `404 NOT_FOUND`.

Response: `204`.

