# API: Nhật ký thao tác

> Trạng thái: ✅ đã chốt.
> Quy ước chung: [README.md](README.md). Bảng: `audit_logs` (chỉ thêm, trigger chặn sửa / xoá, D-68).

### GET /admin/audit-logs

| | |
|---|---|
| Quyền | `audit.view` (SA) |
| Use case | UC-28 |

Query: `action`, `actorId`, `targetType`, `targetId`, `from`, `to`, `page`, `limit` (tối đa 100).

```json
{
  "data": [
    {
      "id": "0193…",
      "actor": { "type": "USER", "id": "…", "displayName": "Cô Hà" },
      "action": "POST_HIDDEN",
      "target": { "type": "POST", "id": "…", "label": "#1234" },
      "details": { "reasonCode": "HARASSMENT" },
      "createdAt": "…"
    }
  ],
  "meta": { "page": 1, "limit": 50, "total": 341, "totalPages": 7 }
}
```

- `actor` là `{ "type": "SYSTEM" }` với việc do cron làm; `{ "type": "DELETED", "id": "…" }` với tài khoản đã xoá.
- `details` **không** chứa nội dung bài / bình luận hay email (D-88).

## Danh mục hành động

Khai báo trong `packages/shared`. Mọi endpoint có ghi nhật ký dùng đúng các mã này.

| Nhóm | Hành động |
|---|---|
| Tài khoản | `USER_REGISTERED`, `DISPLAY_NAME_CHANGED`, `RENAME_REQUIRED`, `PRIVATE_PROFILE_VIEWED`, `DELETION_REQUESTED`, `DELETION_CANCELLED`, `DELETION_DEFERRED`, `ACCOUNT_DELETED` |
| Bài | `POST_SUBMITTED`, `POST_WITHDRAWN`, `POST_SELF_HIDDEN`, `POST_APPROVED`, `POST_REJECTED`, `POST_TOPIC_CHANGED`, `POST_HIDDEN`, `POST_RESTORED` |
| Bình luận | `COMMENT_QUEUED`, `COMMENT_SELF_HIDDEN`, `COMMENT_APPROVED`, `COMMENT_REJECTED`, `COMMENT_HIDDEN`, `COMMENT_RESTORED`, `COMMENT_AUTO_HIDDEN` |
| Báo cáo | `REPORTS_RESOLVED` |
| Danh tính | `IDENTITY_REQUESTED`, `IDENTITY_REQUEST_CANCELLED`, `IDENTITY_REQUEST_APPROVED`, `IDENTITY_REQUEST_REJECTED`, `IDENTITY_VIEWED` |
| Khoá | `USER_BLOCKED`, `USER_UNBLOCKED` |
| Quản trị | `MODERATOR_ADDED`, `MODERATOR_REMOVED`, `SETTING_CHANGED`, `TOPIC_CREATED`, `TOPIC_UPDATED` |
