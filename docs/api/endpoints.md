# Danh mục endpoint

> Trạng thái: ✅ danh mục đã chốt (D-89 → D-91).
> Base `/api/v1`. Quy ước: [README.md](README.md). Chi tiết từng endpoint viết trong file tài nguyên ở cột "File".
> Cột "Quyền": `—` = công khai; `auth` = chỉ cần đăng nhập (và đã xong hồ sơ). Bảng ánh xạ role → quyền ở [cuối file](#bảng-quyền-rbac).

## Công khai và người dùng

| Method | Đường dẫn | Quyền | UC | File |
|---|---|---|---|---|
| GET | `/auth/google` | — | UC-04 | auth |
| GET | `/auth/google/callback` | — | UC-04 | auth |
| POST | `/auth/logout` | auth | UC-04 | auth |
| GET | `/auth/me` (người dùng hiện tại + danh sách quyền) | — | UC-04 | auth |
| POST | `/me/onboarding` (form hồ sơ lần đầu) | đăng nhập | UC-05 | me |
| PATCH | `/me/profile` | auth | UC-06 | me |
| PUT | `/me/private-profile` (SĐT, ngày sinh, địa chỉ) | auth | UC-06 | me |
| GET | `/me/private-profile` | auth | UC-06 | me |
| POST | `/me/avatar` (tải ảnh đại diện, multipart) | auth | UC-05, 06 | me |
| GET | `/me/posts` | auth | UC-08 | me |
| GET | `/me/posts/{id}` | auth (chủ bài) | UC-08 | me |
| POST | `/me/posts/{id}/withdraw` | auth (chủ bài) | UC-08 | me |
| POST | `/me/posts/{id}/hide` | auth (chủ bài) | UC-08 | me |
| POST | `/me/deletion-request` | auth | UC-32 | me |
| DELETE | `/me/deletion-request` | auth | UC-32 | me |
| GET | `/posts` (kho bài: tìm kiếm, lọc chủ đề) | — | UC-01 | posts |
| GET | `/posts/{number}` | — | UC-02 | posts |
| POST | `/posts` | `post.create` | UC-07 | posts |
| POST | `/media` (một ảnh, multipart) | `post.create` | UC-07 | uploads |
| GET | `/posts/{number}/comments` | — | UC-02 | comments |
| POST | `/posts/{number}/comments` | `comment.create` | UC-09 | comments |
| POST | `/comments/{id}/hide` | auth (chủ bình luận) | UC-10 | comments |
| PUT | `/posts/{number}/reaction` | `reaction.create` | UC-11 | reactions |
| DELETE | `/posts/{number}/reaction` | auth | UC-11 | reactions |
| GET | `/posts/{number}/reactions` (ai đã thả, lọc theo loại) | auth | UC-11 | reactions |
| PUT | `/comments/{id}/reaction` | `reaction.create` | UC-11 | reactions |
| DELETE | `/comments/{id}/reaction` | auth | UC-11 | reactions |
| GET | `/comments/{id}/reactions` | auth | UC-11 | reactions |
| POST | `/reports` | `report.create` | UC-12 | reports |
| GET | `/notifications` | auth | UC-13 | notifications |
| GET | `/notifications/unread-count` | auth | UC-13 | notifications |
| POST | `/notifications/read` (đánh dấu đã đọc) | auth | UC-13 | notifications |
| PUT | `/posts/{number}/mute` (tắt thông báo của bài) | auth | UC-13 | notifications |
| DELETE | `/posts/{number}/mute` | auth | UC-13 | notifications |
| GET | `/config/public` (thông tin trường, nội quy, chủ đề, loại cảm xúc, lý do báo cáo) | — | UC-01, 03 | config |
| GET | `/transparency` (số lần xem danh tính theo tháng) | — | UC-03 | config |
| GET | `/health` (kiểm tra hệ thống còn chạy, không trả dữ liệu) | — | — | internal |

## Quản trị (`/admin`)

| Method | Đường dẫn | Quyền | UC | File |
|---|---|---|---|---|
| GET | `/admin/posts/queue` | `post.review` | UC-14 | moderation |
| GET | `/admin/posts/{id}` | `post.review` | UC-14 | moderation |
| POST | `/admin/posts/{id}/approve` | `post.review` | UC-14 | moderation |
| POST | `/admin/posts/{id}/reject` | `post.review` | UC-14 | moderation |
| PATCH | `/admin/posts/{id}/topic` | `post.review` | UC-14 | moderation |
| POST | `/admin/posts/{id}/hide` | `content.hide` | UC-16 | moderation |
| POST | `/admin/posts/{id}/restore` | `content.restore` | UC-24 | moderation |
| GET | `/admin/comments/queue` (chờ duyệt + tự ẩn do báo cáo) | `comment.review` | UC-15, 17 | moderation |
| GET | `/admin/comments/{id}` (xem bình luận và bài chứa nó, kể cả đã ẩn) | `comment.review` | UC-15, 17 | moderation |
| POST | `/admin/comments/{id}/approve` | `comment.review` | UC-15, 17 | moderation |
| POST | `/admin/comments/{id}/reject` | `comment.review` | UC-15 | moderation |
| POST | `/admin/comments/{id}/hide` | `content.hide` | UC-16 | moderation |
| POST | `/admin/comments/{id}/restore` | `content.restore` | UC-24 | moderation |
| GET | `/admin/reports` | `report.review` | UC-17 | reports |
| POST | `/admin/reports/{id}/resolve` | `report.review` | UC-17 | reports |
| GET | `/admin/identity-requests` | `identity.request` | UC-19, 22 | identity-requests |
| POST | `/admin/identity-requests` | `identity.request` | UC-19 | identity-requests |
| POST | `/admin/identity-requests/{id}/cancel` | `identity.request` (người gửi) | UC-19 | identity-requests |
| POST | `/admin/identity-requests/{id}/approve` | `identity.decide` | UC-22 | identity-requests |
| POST | `/admin/identity-requests/{id}/reject` | `identity.decide` | UC-22 | identity-requests |
| GET | `/admin/identity/{targetType}/{targetId}` (**endpoint duy nhất trả danh tính**) | `identity.view.direct`, hoặc `identity.request` + yêu cầu đã duyệt còn hạn | UC-19, 23 | identity-requests |
| GET | `/admin/blocks` | `user.block.short` | UC-18, 25 | blocks |
| POST | `/admin/blocks` (khoá theo người dùng, hoặc theo "tác giả của nội dung") | `user.block.short` / `user.block.long` theo thời hạn | UC-18, 25 | blocks |
| POST | `/admin/blocks/{id}/lift` | `user.block.long` | UC-25 | blocks |
| GET | `/admin/users` | `user.manage` | UC-26 | admin |
| GET | `/admin/users/{id}` (trạng thái, lượt khoá, yêu cầu đang mở) | `user.manage` | UC-26, 30 | admin |
| POST | `/admin/users/{id}/require-rename` | `user.require-rename` | UC-20 | admin |
| GET | `/admin/users/{id}/private-profile` | `user.private-profile.view` | — | admin |
| GET | `/admin/moderators` | `moderator.manage` | UC-26 | admin |
| POST | `/admin/moderators` | `moderator.manage` | UC-26 | admin |
| DELETE | `/admin/moderators/{email}` | `moderator.manage` | UC-26 | admin |
| GET | `/admin/deletion-requests` | `account.delete` | UC-30 | admin |
| POST | `/admin/deletion-requests/{id}/complete` | `account.delete` | UC-30 | admin |
| POST | `/admin/deletion-requests/{id}/defer` | `account.delete` | UC-30 | admin |
| GET | `/admin/stats` | `stats.basic` / `stats.full` | UC-21, 29 | admin |
| GET | `/admin/summary` (số việc đang chờ cho huy hiệu menu: bài, bình luận, báo cáo, yêu cầu xem danh tính, yêu cầu xoá) | bất kỳ quyền quản trị nào; chỉ đếm mục người đó được xem | UC-14 → 30 | admin |
| GET | `/admin/settings` | `settings.manage` | UC-27 | config |
| PUT | `/admin/settings/{key}` | `settings.manage` | UC-27 | config |
| GET, POST, PATCH | `/admin/topics`, `/admin/topics/{id}` | `settings.manage` | UC-27 | config |
| GET | `/admin/audit-logs` | `audit.view` | UC-28 | audit-logs |

## Nội bộ (cron)

| Method | Đường dẫn | Bảo vệ | Việc | Nguồn |
|---|---|---|---|---|
| POST | `/internal/cron/urgent-reminders` | `X-Cron-Secret` | Nhắc yêu cầu khẩn quá 1 giờ | BR-ANON-12 |
| POST | `/internal/cron/cleanup` | `X-Cron-Secret` | Dọn thông báo, phiên hết hạn, ảnh không gắn bài | D-81 |

**Tổng: 81 endpoint** (37 công khai / người dùng, 42 quản trị, 2 nội bộ).

## Bảng quyền (RBAC)

| Quyền | User | Moderator | Super Admin |
|---|:-:|:-:|:-:|
| `post.create`, `comment.create`, `reaction.create`, `report.create` | ✓ | ✓ | ✓ |
| `post.review`, `comment.review`, `report.review` | | ✓ | ✓ |
| `content.hide` | | ✓ | ✓ |
| `content.restore` | | | ✓ |
| `user.block.short` (≤ 24h) | | ✓ | ✓ |
| `user.block.long` (dài hạn, vĩnh viễn, gỡ khoá) | | | ✓ |
| `user.require-rename` | | ✓ | ✓ |
| `identity.request` | | ✓ | |
| `identity.decide`, `identity.view.direct` | | | ✓ |
| `stats.basic` | | ✓ | ✓ |
| `stats.full`, `audit.view`, `settings.manage`, `moderator.manage`, `user.manage`, `user.private-profile.view`, `account.delete` | | | ✓ |

Ngoài RBAC, các kiểm tra **theo đối tượng** (D-62) ghi ở từng endpoint: chủ bài / chủ bình luận, không tự duyệt bài của mình (BR-OWN-05), yêu cầu xem danh tính đã duyệt và còn hạn 7 ngày (BR-ANON-15), đang bị khoá (BR-BLOCK-02), đã xong hồ sơ (BR-PROF-01), bị yêu cầu đổi tên (BR-PROF-06).

## Ghi chú hành vi (phát hiện khi rà soát)

- **"Gửi lại" bài bị từ chối** (D-52) không cần endpoint riêng: `POST /posts` nhận thêm trường `resubmittedFromId`.
- **Trả lời bình luận**: `POST /posts/{number}/comments` nhận `replyToId`; server tự tính `parent_id` và `depth` (tối đa 3, D-41).
- **Giữ lại bình luận tự ẩn do báo cáo** (`AUTO_HIDDEN` → `VISIBLE`) dùng `/admin/comments/{id}/approve`. Khi Moderator giữ lại hoặc ẩn bình luận đó, các báo cáo đang mở trên nó **tự đóng** theo.
- **Người đang bị khoá** vẫn tự ẩn được bài / bình luận của mình và bỏ cảm xúc: khoá chỉ chặn tạo mới (BR-BLOCK-02).
- **Danh sách người đã thả cảm xúc** có (D-91): `GET .../reactions`. Response của bài / bình luận vẫn chỉ trả số đếm theo loại và cảm xúc của chính người xem.
- **Xoá ảnh khỏi form trước khi đăng**: không cần endpoint, cron dọn ảnh không gắn bài (D-81).

