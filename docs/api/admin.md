# API: Quản trị hệ thống

> Trạng thái: ✅ đã chốt.
> Quy ước chung: [README.md](README.md). Bảng quản trị dùng phân trang theo số trang (D-83).

## Người dùng

### GET /admin/users

| | |
|---|---|
| Quyền | `user.manage` (SA) |
| Use case | UC-26 |

Query: `q` (tên hiển thị hoặc email), `role`, `status`, `blocked`, `page`, `limit`. Mỗi mục: `id`, `displayName`, `email`, `role`, `status`, `isBlocked`, `profileCompleted`, `createdAt`.

### GET /admin/users/{id}

Quyền `user.manage`. Thêm: lượt khoá đang hiệu lực, **vụ việc đang mở** (yêu cầu xem danh tính đang chờ trên nội dung của người này, số báo cáo đang mở, yêu cầu xoá tài khoản), số bài theo trạng thái. Dùng trước khi khoá dài hạn hoặc xoá tài khoản (BR-ACC-05).

### POST /admin/users/{id}/require-rename

| | |
|---|---|
| Quyền | `user.require-rename` |
| Use case | UC-20 |
| Quy tắc | BR-PROF-06, D-103 |
| Ghi nhật ký | `RENAME_REQUIRED` |

Request `{ "reasonCode": "…", "note": "…" }`. Đặt `rename_required_at`, báo cho người dùng. Đã bị yêu cầu → `409 ALREADY_PROCESSED`. Moderator chỉ yêu cầu được với **User** (như BR-BLOCK-07).

Moderator lấy `id` người dùng từ tác giả của nội dung **công khai**; nội dung ẩn danh không có `id` nên không thể dùng ở đây.

### GET /admin/users/{id}/private-profile

| | |
|---|---|
| Quyền | `user.private-profile.view` (SA) |
| Quy tắc | BR-PROF-09, D-42 |
| Ghi nhật ký | `PRIVATE_PROFILE_VIEWED` (mỗi lần xem) |

Trả SĐT, ngày sinh, địa chỉ. Header `Cache-Control: no-store`.

---

## Moderator

### GET /admin/moderators

Quyền `moderator.manage`. Danh sách email được cấp quyền, người cấp, thời điểm, tài khoản tương ứng (nếu người đó đã đăng nhập).

### POST /admin/moderators

| | |
|---|---|
| Quyền | `moderator.manage` |
| Use case | UC-26 |
| Ghi nhật ký | `MODERATOR_ADDED` |

Request `{ "email": "…" }`, chuẩn hoá chữ thường. Email đã là SA → `400`. Đã có → `409`. Nếu người đó đã có tài khoản thì đổi role **ngay**, không chờ lần đăng nhập sau.

### DELETE /admin/moderators/{email}

Quyền `moderator.manage`. Thu hồi quyền; tài khoản tương ứng về `USER` **ngay**, có hiệu lực ở request kế tiếp vì role được đọc lại mỗi request (D-79). Ghi nhật ký `MODERATOR_REMOVED`. Yêu cầu xem danh tính đã được duyệt của người này hết hiệu lực theo (không còn quyền `identity.request`).

---

## Yêu cầu xoá tài khoản

Luồng: [account-deletion.md](../sequences/account-deletion.md).

### GET /admin/deletion-requests

Quyền `account.delete`. Query `status`, `page`. Mỗi mục kèm **cảnh báo vụ việc đang mở** như `GET /admin/users/{id}` (BR-ACC-05).

### POST /admin/deletion-requests/{id}/complete

| | |
|---|---|
| Quyền | `account.delete` |
| Use case | UC-30 |
| Quy tắc | BR-ACC-01, 03, 04, D-63 → 65, hiến pháp III (ngoại lệ) |
| Ghi nhật ký | `ACCOUNT_DELETED` (**không** ghi email) |

Request `{ "confirmation": "<email của tài khoản>" }`. Sai → `400 CONFIRMATION_MISMATCH`.

Một transaction:
1. Khoá yêu cầu, phải `PENDING` hoặc `DEFERRED`.
2. Xoá `google_sub`, `email`; tên thành "Tài khoản đã xoá"; ảnh về mặc định; xoá dòng `user_private_profiles`; `status = DELETED`.
3. Huỷ mọi phiên; xoá thông báo của người này.
4. Bài `PENDING` → `WITHDRAWN`. `hideAllContent = true` thì bài và bình luận đang hiện → `HIDDEN` (`AUTHOR`).
5. Yêu cầu → `COMPLETED`.

Sau khi commit: xoá ảnh đại diện trên R2. Lỗi thì để cron dọn sau (không chặn việc xoá).

### POST /admin/deletion-requests/{id}/defer

Quyền `account.delete`. Request `{ "reason": "…" }` bắt buộc. → `DEFERRED`, báo cho người yêu cầu kèm lý do (BR-ACC-05). Ghi nhật ký `DELETION_DEFERRED`.

---

## Thống kê và huy hiệu

### GET /admin/stats

| | |
|---|---|
| Quyền | `stats.basic` hoặc `stats.full` |
| Use case | UC-21, UC-29 |

Query `from`, `to` (mặc định 30 ngày gần nhất). Trả theo quyền (D-106):

| Nhóm số liệu | `stats.basic` (Moderator) | `stats.full` (SA) |
|---|:-:|:-:|
| Bài gửi / duyệt / từ chối / ẩn theo ngày | ✓ | ✓ |
| Thời gian chờ duyệt trung bình | ✓ | ✓ |
| Bình luận, báo cáo theo ngày | ✓ | ✓ |
| Người dùng mới, người dùng hoạt động | | ✓ |
| Yêu cầu xem danh tính, lượt khoá | | ✓ |
| Số liệu theo từng Moderator | | ✓ |

### GET /admin/summary

Quyền: bất kỳ quyền quản trị nào. Chỉ đếm những mục người gọi được xem:

```json
{ "data": { "postQueue": 5, "commentQueue": 2, "openReports": 1, "identityRequests": 0, "deletionRequests": 0 } }
```

Trình duyệt gọi cùng nhịp với số thông báo chưa đọc (BR-NOTI-06).

