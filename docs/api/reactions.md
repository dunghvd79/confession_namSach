# API: Cảm xúc

> Trạng thái: ✅ đã chốt.
> Quy ước chung: [README.md](README.md). Quy tắc: BR-REACT-01 → 04.

Loại cảm xúc: `LIKE` (thích), `LOVE` (thương), `HAHA`, `WOW`, `SAD` (buồn), khai báo trong `packages/shared` (D-61, D-62).

### PUT /posts/{number}/reaction · PUT /comments/{id}/reaction

| | |
|---|---|
| Mục đích | Thả hoặc đổi cảm xúc |
| Quyền | `reaction.create` |
| Use case | UC-11 |
| Quy tắc | BR-REACT-01, 02, BR-BLOCK-02, BR-PROF-01, 06 |
| Ghi nhật ký | Không |

Request: `{ "type": "LOVE" }`.

Response 200: `{ "data": { "counts": { … }, "total": 15, "mine": "LOVE" } }`.

- Bài phải `PUBLISHED`; bình luận phải `VISIBLE` và bài chứa nó `PUBLISHED`. Không thì `404`.
- Đã có cảm xúc thì đổi `type` (mỗi người một cảm xúc, khoá chính ghép).
- Đang bị khoá → `403 ACCOUNT_BLOCKED`.

### DELETE /posts/{number}/reaction · DELETE /comments/{id}/reaction

Quyền: đã đăng nhập. Bỏ cảm xúc của mình; chưa có thì vẫn trả `204` (chạy lặp không hại). Người đang bị khoá vẫn bỏ được.

### GET /posts/{number}/reactions · GET /comments/{id}/reactions

| | |
|---|---|
| Mục đích | Danh sách người đã thả cảm xúc |
| Quyền | Đã đăng nhập (D-92) |
| Use case | UC-11 |
| Quy tắc | BR-REACT-03, 04, D-71 |

Query: `type` (lọc theo loại, không bắt buộc), `cursor`, `limit`. Mới nhất trước.

```json
{
  "data": [
    { "type": "LOVE", "user": { "type": "USER", "id": "…", "displayName": "Minh", "avatarUrl": "…" } },
    { "type": "LIKE", "user": { "type": "ANONYMOUS" } }
  ],
  "meta": { "nextCursor": null }
}
```

`user` dựng bằng hàm hiển thị tác giả chung, thêm một luật: người thả là **tác giả của chính nội dung ẩn danh này** → `{ "type": "ANONYMOUS" }` (BR-REACT-04). Tài khoản đã xoá → `{ "type": "DELETED" }`.
