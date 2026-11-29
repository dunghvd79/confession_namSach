# API: Thông báo

> Trạng thái: ✅ đã chốt (D-60, D-101).
> Quy ước chung: [README.md](README.md). Quy tắc: BR-NOTI-01 → 06. Dữ liệu: `notifications`, `notification_actors`, `post_notification_mutes` ([erd.md](../database/erd.md)).

## Loại thông báo

| `type` | Gộp | Người nhận | Câu hiển thị (ví dụ) |
|---|:-:|---|---|
| `POST_COMMENTED` | ✓ | Tác giả bài | "Minh và 3 người khác đã bình luận về bài viết #1234 của bạn" |
| `COMMENT_REPLIED` | ✓ | Người viết bình luận được trả lời | "Ẩn danh đã trả lời bình luận của bạn" |
| `POST_REACTED` | ✓ | Tác giả bài | "Minh, Lan và 10 người khác đã bày tỏ cảm xúc về bài viết #1234 của bạn" |
| `COMMENT_REACTED` | ✓ | Người viết bình luận | "Lan đã bày tỏ cảm xúc về bình luận của bạn" |
| `THREAD_ACTIVITY` | ✓ | Người từng bình luận bài (trừ tác giả bài) | "Lan cũng đã bình luận về bài viết #1234" |
| `POST_APPROVED` / `POST_REJECTED` / `POST_HIDDEN` / `POST_RESTORED` | | Tác giả bài | Kèm lý do nếu có (BR-OWN-04) |
| `COMMENT_REJECTED` / `COMMENT_HIDDEN` | | Người viết bình luận | Kèm lý do |
| `IDENTITY_REQUEST_DECIDED` | | Moderator đã gửi yêu cầu | Duyệt / từ chối kèm ghi chú |
| `RENAME_REQUIRED` | | Người bị yêu cầu đổi tên | |
| `DELETION_REQUEST_DEFERRED` | | Người yêu cầu xoá tài khoản | Kèm lý do tạm hoãn (BR-ACC-05) |

Danh sách loại khai báo trong `packages/shared` (D-62); thêm loại mới không cần sửa database.

## Cách tạo thông báo

Module thông báo **nghe sự kiện nghiệp vụ** (D-62), các module khác không gọi trực tiếp.

1. Xác định người nhận theo bảng trên. **Bỏ qua**:
   - chính người thực hiện (không tự báo cho mình);
   - người đã tắt thông báo của bài đó (`post_notification_mutes`), trừ thông báo kiểm duyệt;
   - tài khoản đã xoá.
2. Loại được gộp: tìm thông báo cùng (`user`, `type`, đối tượng). Có thì thêm người vào `notification_actors`, tăng `actor_count`, đặt `read_at = NULL`, cập nhật `updated_at`. Chưa có thì tạo mới.
3. Lưu `is_anonymous` cho từng người thực hiện. Khi dựng câu hiển thị, người ẩn danh luôn thành "Ẩn danh" qua hàm hiển thị tác giả chung (BR-NOTI-04, D-71).
4. Nội dung liên quan sau đó bị ẩn: thông báo vẫn còn, bấm vào thì trang đích hiện "Nội dung không còn hiển thị".

---

### GET /notifications

| | |
|---|---|
| Quyền | Đã đăng nhập |
| Use case | UC-13 |

Query: `cursor`, `limit` (1–50). Mới nhất (theo `updated_at`) trước.

```json
{
  "data": [
    {
      "id": "0193…",
      "type": "POST_REACTED",
      "actors": [
        { "type": "USER", "id": "…", "displayName": "Minh", "avatarUrl": "…" },
        { "type": "ANONYMOUS" }
      ],
      "actorCount": 12,
      "target": { "type": "POST", "postNumber": 1234, "commentId": null },
      "payload": null,
      "isRead": false,
      "updatedAt": "2026-11-29T08:30:00.000Z"
    }
  ],
  "meta": { "nextCursor": "…" }
}
```

`actors` chỉ gồm tối đa 2 người gần nhất; phần còn lại thể hiện qua `actorCount`. Câu hiển thị do frontend dựng từ `type` + `actors` + `actorCount`.

### GET /notifications/unread-count

Quyền: đã đăng nhập. Response `{ "data": { "count": 5 } }`. Trình duyệt gọi khoảng 30–60 giây một lần và khi quay lại tab (BR-NOTI-06). Truy vấn chỉ đếm, có chỉ mục (`user_id`, `read_at`).

### POST /notifications/read

Quyền: đã đăng nhập. Request `{ "ids": ["…"] }` hoặc `{ "all": true }`. Chỉ đánh dấu thông báo của chính mình. Response `204`.

### PUT /posts/{number}/mute · DELETE /posts/{number}/mute

| | |
|---|---|
| Mục đích | Tắt / bật lại thông báo của một bài |
| Quyền | Đã đăng nhập |
| Quy tắc | BR-NOTI-05 |

Bài phải `PUBLISHED`. Chạy lặp không hại; response `204`. Thông báo kiểm duyệt về bài của chính mình **không** bị tắt.
