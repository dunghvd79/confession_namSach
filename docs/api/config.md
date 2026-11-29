# API: Cấu hình và trang công khai

> Trạng thái: ✅ đã chốt.
> Quy ước chung: [README.md](README.md). Quy tắc: D-43, D-62, D-70, D-77.

### GET /config/public

| | |
|---|---|
| Quyền | Công khai |
| Use case | UC-01, UC-03 |

```json
{
  "data": {
    "school": { "name": "…", "logoUrl": "…" },
    "rules": "…nội quy (Markdown)…",
    "topics": [{ "id": "…", "name": "Tâm sự", "slug": "tam-su" }],
    "reactionTypes": ["LIKE", "LOVE", "HAHA", "WOW", "SAD"],
    "reportReasons": ["SPAM", "HARASSMENT", "ADULT_VIOLENCE", "PERSONAL_INFO", "OTHER"],
    "limits": { "postLength": [10, 5000], "commentLength": [1, 1000], "imagesPerPost": 4, "originalImageMaxMb": 15 }
  }
}
```

- `limits` chỉ gồm giới hạn **để frontend kiểm tra trước**, đã công khai trong tài liệu. **Không** trả ngưỡng chống spam hay danh sách từ khoá (D-43).
- Cho phép cache ngắn (khoảng 1 phút) vì ít thay đổi.

### GET /transparency

| | |
|---|---|
| Quyền | Công khai |
| Use case | UC-03 |
| Quy tắc | BR-ANON-10, D-58 |

```json
{ "data": [{ "month": "2026-11", "identityDisclosures": 1 }] }
```

Từng tháng kể từ khi ra mắt, đếm từ `audit_logs` và `identity_requests` (xem [identity-requests.md](identity-requests.md)).

---

### GET /admin/settings · PUT /admin/settings/{key}

| | |
|---|---|
| Quyền | `settings.manage` (SA) |
| Use case | UC-27 |
| Ghi nhật ký | `SETTING_CHANGED` (giá trị cũ và mới; nhật ký chỉ SA xem) |

Mỗi khoá có schema Zod riêng trong `packages/shared`; giá trị sai → `400 VALIDATION_FAILED`. Khoá không tồn tại → `404`.

| Khoá | Nội dung | Quy tắc |
|---|---|---|
| `school.info` | Tên trường, logo | |
| `rules.content` | Nội quy (Markdown) | BR-PROF-07 |
| `limits.postsPer24h` | Số lần gửi bài trong 24 giờ trượt | BR-BLOCK-05, 06 |
| `limits.commentsPerMinute` | Số bình luận / phút | BR-BLOCK-05 |
| `limits.reportsPerHour` | Số báo cáo / giờ | BR-REP-04 |
| `limits.pendingImagesPerUser` | Số ảnh chưa gắn bài | BR-MEDIA-07 |
| `comments.newAccountDays` | Tài khoản mới (N ngày) | BR-CMT-03 |
| `comments.autoHideReportThreshold` | Số người báo cáo để tự ẩn (M) | BR-CMT-04 |
| `keywords.banned` | Danh sách từ cấm | BR-CMT-02, BR-POST-05 |
| `keywords.suspicious` | Danh sách từ nghi vấn | BR-CMT-02, BR-POST-05 |

Tên khoá công khai được (nằm trong repo); **giá trị** thì không (D-43). Giá trị ban đầu nạp từ biến môi trường `INITIAL_*` khi khoá chưa có trong database (D-70).

### GET /admin/topics · POST /admin/topics · PATCH /admin/topics/{id}

| | |
|---|---|
| Quyền | `settings.manage` |
| Use case | UC-27 |
| Ghi nhật ký | `TOPIC_CREATED`, `TOPIC_UPDATED` |

- `POST`: `{ "name": "…", "slug": "…" }`; `slug` tự sinh từ tên nếu bỏ trống, phải duy nhất.
- `PATCH`: `name`, `sortOrder`, `isActive`.
- **Không có xoá**: bài cũ vẫn tham chiếu chủ đề. Muốn bỏ thì tắt (`isActive = false`): chủ đề biến mất khỏi danh sách chọn và bộ lọc, bài cũ vẫn giữ.
