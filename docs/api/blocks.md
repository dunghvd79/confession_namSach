# API: Khoá tài khoản

> Trạng thái: ✅ đã chốt.
> Quy ước chung: [README.md](README.md). Quy tắc: BR-BLOCK-01 → 04, 07, BR-ANON-08, 14, D-56.

Thời hạn (`duration`): `H1`, `H24` (Moderator và SA); `D3`, `D7`, `D30`, `PERMANENT` (chỉ SA) (BR-BLOCK-03).

### GET /admin/blocks

| | |
|---|---|
| Quyền | `user.block.short` |
| Use case | UC-18, UC-25 |

Query: `active` (`true` mặc định), `page`, `limit` (bảng quản trị, D-83). Mỗi mục:

```json
{
  "id": "0193…",
  "subject": { "type": "ANONYMOUS_AUTHOR", "source": { "type": "POST", "id": "…", "postNumber": 1234 } },
  "reasonCode": "HARASSMENT",
  "note": "…",
  "startsAt": "…",
  "endsAt": "…",
  "createdBy": { "id": "…", "displayName": "Cô Hà" },
  "liftedAt": null
}
```

- Lượt khoá tạo từ **nội dung ẩn danh**: Moderator thấy `ANONYMOUS_AUTHOR` + liên kết nội dung, không thấy tên (D-56). SA thấy thêm người bị khoá.
- Lượt khoá khác: `{ "type": "USER", "id", "displayName", "avatarUrl" }`.

### POST /admin/blocks

| | |
|---|---|
| Quyền | `user.block.short` với `H1`, `H24`; `user.block.long` với các thời hạn còn lại |
| Use case | UC-18, UC-25 |
| Quy tắc | BR-BLOCK-01 → 04, BR-ANON-08 |
| Ghi nhật ký | `USER_BLOCKED` |

Chọn **một** trong hai cách chỉ định người bị khoá:

| Trường | Kiểu | Ghi chú |
|---|---|---|
| `userId` | uuid | Khoá theo người dùng (khi đã biết, ví dụ tác giả nội dung công khai) |
| `source` | `{ "type": "POST" \| "COMMENT", "id": uuid }` | Khoá **tác giả của nội dung** mà không cần biết là ai (BR-ANON-08) |
| `duration` | string | ✓ Như trên |
| `reasonCode` | string | ✓ Danh mục BR-MOD-04 |
| `note` | string | Bắt buộc khi `OTHER` |

**Lỗi riêng**: `403 FORBIDDEN` (thời hạn vượt quyền, hoặc khoá người không được khoá: Moderator chỉ khoá User, không ai khoá SA, BR-BLOCK-07); `400 CANNOT_BLOCK_SELF`.

**Xử lý**

1. Xác định người bị khoá từ `userId` hoặc từ tác giả của `source`. Server **không trả** mã người bị khoá về cho Moderator khi khoá theo `source`.
2. Tạo lượt khoá, `ends_at = now + duration` (`NULL` nếu vĩnh viễn). Đang có lượt khoá khác thì vẫn tạo; hiệu lực là lượt **kết thúc muộn nhất**.
3. Có hiệu lực ngay ở request tiếp theo của người bị khoá (D-79).

### POST /admin/blocks/{id}/lift

| | |
|---|---|
| Quyền | `user.block.long` |
| Use case | UC-25 |
| Ghi nhật ký | `USER_UNBLOCKED` |

Request `{ "note": "…" }`. Đặt `lifted_by`, `lifted_at`. Lượt khoá đã hết hạn hoặc đã gỡ → `409 ALREADY_PROCESSED`.

