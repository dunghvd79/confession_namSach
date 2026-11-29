# API: Yêu cầu xem danh tính

> Trạng thái: ✅ đã chốt.
> Quy ước chung: [README.md](README.md). Vòng đời: [identity-request-lifecycle.md](../sequences/identity-request-lifecycle.md). Quy tắc: BR-ANON-03 → 16, hiến pháp II.

Lý do (`reasonCode`): `THREAT` (đe doạ / bạo lực), `SELF_HARM` (nguy cơ tự hại), `BULLYING` (bắt nạt / bôi nhọ), `SPAM`, `OTHER`. Hai lý do đầu là **khẩn** (BR-ANON-05, 09).

Trạng thái `PENDING` quá 72 giờ được trả về là `EXPIRED` và mọi thao tác trên nó bị chặn (tính lúc đọc, BR-ANON-11).

---

### POST /admin/identity-requests

| | |
|---|---|
| Quyền | `identity.request` |
| Use case | UC-19 |
| Quy tắc | BR-ANON-03, 05, 09 |
| Ghi nhật ký | `IDENTITY_REQUESTED` |

| Trường | Kiểu | Bắt buộc | Ràng buộc |
|---|---|---|---|
| `targetType` | `POST` \| `COMMENT` | ✓ | |
| `targetId` | uuid | ✓ | Nội dung **ẩn danh**, ở bất kỳ trạng thái nào |
| `reasonCode` | string | ✓ | Như trên |
| `description` | string | ✓ | 10–1000 ký tự |

**Lỗi riêng**: `400 NOT_ANONYMOUS` (nội dung công khai, đã biết tác giả); `409 REQUEST_ALREADY_PENDING` (người này đã có yêu cầu đang chờ cho cùng nội dung).

**Xử lý**

1. Tạo yêu cầu, `is_urgent` theo lý do.
2. Khẩn: gửi email cho SA **ngay trong request**. Gửi lỗi thì yêu cầu vẫn được tạo; cột `alert_sent_at` để trống, cron 15 phút sẽ gửi lại (D-81). Nhờ vậy lỗi của Resend không làm mất cảnh báo.

### GET /admin/identity-requests

| | |
|---|---|
| Quyền | `identity.request` (chỉ thấy yêu cầu của mình) hoặc `identity.decide` (thấy tất cả) |
| Use case | UC-19, UC-22 |

Query: `status`, `cursor`, `limit`. SA: khẩn trước, rồi cũ nhất trước. Mỗi mục gồm lý do, mô tả, nội dung liên quan (trích đoạn, mã bài), người gửi yêu cầu, trạng thái, `accessExpiresAt`. **Không** chứa danh tính tác giả.

### POST /admin/identity-requests/{id}/cancel

Quyền: `identity.request`, chính người gửi. `PENDING` → `CANCELLED`. Ghi nhật ký `IDENTITY_REQUEST_CANCELLED`.

### POST /admin/identity-requests/{id}/approve

| | |
|---|---|
| Quyền | `identity.decide` |
| Use case | UC-22 |
| Quy tắc | BR-ANON-04, 06, 15, D-57 |
| Ghi nhật ký | `IDENTITY_REQUEST_APPROVED` |

Request: `{ "note": "…" }` (không bắt buộc). Khoá dòng; phải `PENDING` và chưa quá 72 giờ (`409 REQUEST_EXPIRED`). Đặt `access_expires_at = now + 7 ngày`. Báo cho Moderator (`IDENTITY_REQUEST_DECIDED`).

### POST /admin/identity-requests/{id}/reject

Quyền `identity.decide`. Request `{ "note": "…" }` **bắt buộc** (D-57). Ghi nhật ký `IDENTITY_REQUEST_REJECTED`; báo cho Moderator.

---

### GET /admin/identity/{targetType}/{targetId}

> **Endpoint duy nhất trong hệ thống trả danh tính người viết nội dung ẩn danh.** Mọi thay đổi ở đây cần test riêng.

| | |
|---|---|
| Quyền | `identity.view.direct` (SA), **hoặc** `identity.request` kèm yêu cầu `APPROVED` của chính người này cho đúng nội dung đó và `access_expires_at` còn hạn |
| Use case | UC-19, UC-23 |
| Quy tắc | BR-ANON-04, 06, 07, 15, 16, D-57, D-58 |
| Ghi nhật ký | `IDENTITY_VIEWED` **mỗi lần gọi**, ghi rõ qua đường nào (SA xem trực tiếp / theo yêu cầu số …) |

**Response 200**

```json
{ "data": { "status": "ACTIVE", "userId": "0193…", "displayName": "Lan", "email": "lan@gmail.com" } }
```

- Moderator: chỉ `displayName` + `email` (D-57). SA: thêm `userId` để tra tiếp trong trang admin.
- Tài khoản đã xoá: `{ "status": "DELETED" }`, không còn gì để trả (BR-ACC-03).
- Header `Cache-Control: no-store`, để trình duyệt và proxy không lưu lại.

**Lỗi riêng**: `400 NOT_ANONYMOUS`; `403 FORBIDDEN` (không có yêu cầu được duyệt còn hạn); `404 NOT_FOUND`.

**Số liệu minh bạch** (D-58): mỗi tháng đếm số yêu cầu được duyệt + số nội dung SA xem trực tiếp (đếm theo nội dung, không đếm lặp nhiều lần mở).
