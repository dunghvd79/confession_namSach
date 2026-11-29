# API: Của tôi

> Trạng thái: ✅ đã chốt.
> Quy ước chung: [README.md](README.md). Mọi endpoint ở đây yêu cầu đã đăng nhập và **chỉ thao tác trên dữ liệu của chính mình**; dữ liệu của người khác trả `404`.

## Hồ sơ

### POST /me/onboarding

| | |
|---|---|
| Mục đích | Form hồ sơ lần đầu |
| Quyền | Đã đăng nhập, **chưa** qua hồ sơ |
| Use case | UC-05 |
| Quy tắc | BR-PROF-01 → 03, 07 |

| Trường | Kiểu | Bắt buộc | Ràng buộc |
|---|---|---|---|
| `displayName` | string | ✓ | 2–30 ký tự sau khi cắt khoảng trắng; không chứa từ cấm |
| `avatarSource` | `GOOGLE` \| `UPLOAD` \| `DEFAULT` | ✓ | `UPLOAD` thì phải đã tải ảnh qua `POST /me/avatar` |
| `acceptRules` | `true` | ✓ | Phải đúng giá trị `true` (BR-PROF-07) |

Đặt `rules_accepted_at`. Tên đặt lần đầu **không** tính vào giới hạn đổi tên 30 ngày (Q-82).

Lỗi riêng: `409 ALREADY_ONBOARDED`, `422 BANNED_KEYWORD`.

### PATCH /me/profile

| | |
|---|---|
| Use case | UC-06 |
| Quy tắc | BR-PROF-02, 03, 05, 06 |
| Ghi nhật ký | `DISPLAY_NAME_CHANGED` (khi đổi tên) |

Trường (đều không bắt buộc): `displayName`, `avatarSource`.

- Đổi tên: tên mới phải khác tên cũ; chưa đủ 30 ngày kể từ lần đổi trước → `409 RENAME_TOO_SOON`, `details.availableAt`.
- **Đang bị yêu cầu đổi tên** (BR-PROF-06): được đổi ngay, bỏ qua giới hạn 30 ngày; đổi xong thì xoá cờ yêu cầu (D-103).
- Người đang bị khoá vẫn sửa được hồ sơ.

### POST /me/avatar

| | |
|---|---|
| Quyền | Đã đăng nhập (kể cả **chưa** qua hồ sơ, vì form hồ sơ lần đầu cần tải ảnh) |
| Use case | UC-05, UC-06 |
| Quy tắc | BR-PROF-03, D-20, D-82 |

`multipart/form-data`, trường `file`. Kiểm tra và xử lý như [`POST /media`](uploads.md), khác ở chỗ: **cắt vuông ở giữa, 256×256**, webp. Ảnh đại diện tải lên trước đó (nếu có) bị xoá khỏi R2. Response `201` `{ "data": { "avatarUrl": "…" } }`.

### GET /me/private-profile · PUT /me/private-profile

| | |
|---|---|
| Use case | UC-06 |
| Quy tắc | BR-PROF-08, 09, D-42 |

```json
{ "phone": "0912345678", "birthDate": "2009-05-01", "address": "…" }
```

| Trường | Ràng buộc |
|---|---|
| `phone` | Không bắt buộc; số Việt Nam 10 chữ số bắt đầu bằng `0`, hoặc `+84` |
| `birthDate` | Không bắt buộc; ngày trong quá khứ |
| `address` | Không bắt buộc; tối đa 255 ký tự |

`PUT` ghi đè cả ba trường (gửi `null` để xoá). Chỉ chủ tài khoản và SA (`GET /admin/users/{id}/private-profile`) đọc được bảng này.

---

## Bài của tôi

### Đối tượng `MyPost`

`PublicPost` ([posts.md](posts.md)) + `status`, `isAnonymous`, `createdAt`, `rejectReasonCode`, `rejectNote`, `hidden` (`{ by, reasonCode, note, at }` hoặc `null`), `resubmittedFromId`. `number` là `null` khi chưa duyệt. Không có thông tin về Moderator đã xử lý.

### GET /me/posts

| | |
|---|---|
| Use case | UC-08 |
| Quy tắc | BR-OWN-01, 09 |

Query: `status` (lọc, không bắt buộc), `cursor`, `limit`. Mọi trạng thái, mới nhất trước. Bài bị ẩn hiện kèm lý do (BR-OWN-09).

### GET /me/posts/{id}

Trả `MyPost`. Không phải bài của mình → `404`.

### POST /me/posts/{id}/withdraw

| | |
|---|---|
| Quy tắc | BR-OWN-02, D-48 |
| Ghi nhật ký | `POST_WITHDRAWN` |

Khoá dòng; bài phải `PENDING` (đã được duyệt hoặc từ chối trong lúc bấm → `409 ALREADY_PROCESSED`). Lần gửi này **vẫn tính** vào giới hạn 24 giờ (BR-BLOCK-06). Response `200` `{ "data": MyPost }`.

### POST /me/posts/{id}/hide

| | |
|---|---|
| Quy tắc | BR-OWN-03, 08 |
| Ghi nhật ký | `POST_SELF_HIDDEN` |

Bài phải `PUBLISHED` → `HIDDEN` (`hidden_by_type = AUTHOR`). Không cần gõ chuỗi xác nhận; giao diện hỏi lại một lần và **báo trước rằng không tự hiện lại được** (BR-OWN-08). Người đang bị khoá vẫn làm được.

---

## Xoá tài khoản

### POST /me/deletion-request

| | |
|---|---|
| Use case | UC-32 |
| Quy tắc | BR-ACC-01, 04, D-63 |
| Ghi nhật ký | `DELETION_REQUESTED` |

Request: `{ "hideAllContent": true }`. Đã có yêu cầu đang chờ (`PENDING` / `DEFERRED`) → `409 DELETION_ALREADY_REQUESTED`. Tạo yêu cầu, phát sự kiện để SA thấy trong trang admin. Người đang bị khoá vẫn gửi được.

### DELETE /me/deletion-request

| | |
|---|---|
| Quy tắc | BR-ACC-06, D-76 |
| Ghi nhật ký | `DELETION_CANCELLED` |

Huỷ yêu cầu đang `PENDING` hoặc `DEFERRED`. Không có yêu cầu đang chờ → `404`. Response `204`.

