# API: Báo cáo vi phạm

> Trạng thái: ✅ đã chốt.
> Quy ước chung: [README.md](README.md). Quy tắc: BR-REP-01 → 05, BR-CMT-04.

### POST /reports

| | |
|---|---|
| Quyền | `report.create` |
| Use case | UC-12 |
| Quy tắc | BR-REP-01 → 05, BR-CMT-04, BR-BLOCK-02 |
| Ghi nhật ký | Không (bản thân bảng `reports` đã là bản ghi); ghi `COMMENT_AUTO_HIDDEN` khi bình luận bị tự ẩn |

| Trường | Kiểu | Bắt buộc | Ràng buộc |
|---|---|---|---|
| `targetType` | `POST` \| `COMMENT` | ✓ | |
| `targetId` | uuid | ✓ | Bài `PUBLISHED`, hoặc bình luận `VISIBLE` trong bài `PUBLISHED` |
| `reasonCode` | string | ✓ | BR-REP-01 |
| `note` | string | | Tối đa 500 ký tự; **bắt buộc** khi `reasonCode = OTHER` |

Response `201` `{ "data": { "id": "…" } }`.

**Lỗi riêng**

| HTTP | `error.code` | Khi nào |
|---|---|---|
| 404 | `NOT_FOUND` | Nội dung không tồn tại hoặc không còn hiện |
| 400 | `CANNOT_REPORT_OWN` | Báo cáo nội dung của chính mình |
| 409 | `ALREADY_REPORTED` | Đã báo cáo nội dung này (BR-REP-02) |
| 429 | `RATE_LIMITED` | Vượt số báo cáo / giờ (BR-REP-04) |
| 403 | `ACCOUNT_BLOCKED` | Đang bị khoá |

**Xử lý** (một transaction)

1. Tạo báo cáo (ràng buộc duy nhất người báo cáo + nội dung).
2. Là **bình luận**: khoá dòng bình luận, đếm số người khác nhau có báo cáo đang mở. Đủ ngưỡng M và bình luận đang `VISIBLE` → `AUTO_HIDDEN`, vào hàng chờ (BR-CMT-04).
3. Là **bài**: chỉ vào danh sách báo cáo, không tự ẩn (BR-REP-03).

---

### GET /admin/reports

| | |
|---|---|
| Quyền | `report.review` |
| Use case | UC-17 |

Query: `status` (`OPEN` mặc định / `RESOLVED`), `targetType`, `cursor`, `limit`. **Gộp theo nội dung bị báo cáo**, cũ nhất trước:

```json
{
  "data": [
    {
      "reportId": "0193…",
      "target": { "type": "POST", "id": "…", "postNumber": 1234, "excerpt": "…", "author": { "type": "ANONYMOUS", "isBlocked": false, "isSelf": false } },
      "reasons": { "HARASSMENT": 3, "OTHER": 1 },
      "notes": ["…"],
      "reportCount": 4,
      "firstReportedAt": "…"
    }
  ],
  "meta": { "nextCursor": null }
}
```

Moderator **không** thấy ai đã báo cáo; SA nhận thêm trường `reporters` (BR-REP-05). `author` dùng `AdminAuthor` ([moderation.md](moderation.md#adminauthor)).

### POST /admin/reports/{id}/resolve

| | |
|---|---|
| Quyền | `report.review` |
| Use case | UC-17 |
| Quy tắc | BR-OWN-05, D-99 |
| Ghi nhật ký | `REPORTS_RESOLVED` |

Request: `{ "resolution": "NO_VIOLATION", "note": "…" }`.

- Đóng **mọi** báo cáo đang mở trên cùng nội dung.
- Dùng khi **không vi phạm**. Có vi phạm thì dùng endpoint ẩn ([moderation.md](moderation.md)); ẩn xong báo cáo tự đóng với kết quả `ACTION_TAKEN`.
- Bình luận đang `AUTO_HIDDEN` → `409 USE_COMMENT_REVIEW`: phải dùng `/admin/comments/{id}/approve` hoặc `/hide` để quyết định hiện lại hay ẩn hẳn.
- Nội dung của chính mình → `403 SELF_APPROVAL`.

