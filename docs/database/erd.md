# Mô hình dữ liệu (ERD)

> Trạng thái: ✅ đã chốt (D-66 → D-78).
> Quy ước chung: [conventions.md](conventions.md). Mọi `id` là UUID v7, mọi thời gian là `timestamptz`, mọi cột "mã" (status, type, reason) là `text` với danh sách hợp lệ trong `packages/shared`.

## Sơ đồ

```mermaid
erDiagram
    users ||--o| user_private_profiles : "có (tuỳ chọn)"
    users ||--o{ sessions : ""
    users ||--o{ posts : "viết"
    users ||--o{ post_images : "tải lên"
    users ||--o{ comments : "viết"
    users ||--o{ post_reactions : ""
    users ||--o{ comment_reactions : ""
    users ||--o{ reports : "báo cáo"
    users ||--o{ blocks : "bị khoá"
    users ||--o{ identity_requests : "Moderator gửi"
    users ||--o{ notifications : "nhận"
    users ||--o{ account_deletion_requests : ""
    topics ||--o{ posts : ""
    posts ||--o{ post_images : ""
    posts ||--o{ comments : ""
    posts ||--o{ post_reactions : ""
    comments ||--o{ comment_reactions : ""
    posts ||--o| posts : "gửi lại từ"
    comments ||--o{ comments : "trả lời"

    users {
        uuid id PK
        text google_sub UK "NULL sau khi xoá tài khoản"
        text email UK "NULL sau khi xoá tài khoản"
        text display_name
        text avatar_source "GOOGLE | UPLOAD | DEFAULT"
        text avatar_ref
        text role "USER | MODERATOR | SUPER_ADMIN"
        text status "ACTIVE | DELETED"
        timestamptz rules_accepted_at
        timestamptz display_name_changed_at
        timestamptz rename_required_at
        timestamptz created_at
        timestamptz deleted_at
    }
    user_private_profiles {
        uuid user_id PK
        text phone
        date birth_date
        text address
    }
    posts {
        uuid id PK
        int public_number UK "cấp lúc duyệt"
        uuid author_id FK
        bool is_anonymous
        text content
        text search_text "đã bỏ dấu, chữ thường"
        uuid topic_id FK
        text status
        uuid resubmitted_from_id FK
        timestamptz created_at
    }
    comments {
        uuid id PK
        uuid post_id FK
        uuid parent_id FK "cấp hiển thị"
        uuid reply_to_id FK "bình luận thực sự được trả lời"
        smallint depth "1..3"
        uuid author_id FK
        bool is_anonymous
        text content
        text status
        timestamptz created_at
    }
    post_reactions {
        uuid post_id PK
        uuid user_id PK
        text type
    }
    comment_reactions {
        uuid comment_id PK
        uuid user_id PK
        text type
    }
    identity_requests {
        uuid id PK
        text target_type
        uuid target_id
        uuid requester_id FK
        text reason_code
        bool is_urgent
        text status
        timestamptz access_expires_at
    }
    blocks {
        uuid id PK
        uuid user_id FK
        uuid created_by FK
        text source_type
        uuid source_id
        timestamptz ends_at "NULL = vĩnh viễn"
        timestamptz lifted_at
    }
    audit_logs {
        uuid id PK
        uuid actor_id FK "NULL = hệ thống"
        text action
        text target_type
        uuid target_id
        jsonb details
        timestamptz created_at
    }
```

Bảng không vẽ quan hệ cho gọn: `topics`, `post_images`, `reports`, `notifications`, `account_deletion_requests`, `moderator_emails`, `settings`, `counters`.

Tổng cộng 20 bảng.

## Từ điển dữ liệu

### Người dùng và đăng nhập

**`users`**: một dòng cho mỗi tài khoản. Tài khoản đã xoá **vẫn giữ dòng** (để các khoá ngoại và nhật ký không bị gãy) nhưng mọi trường cá nhân bị xoá.

| Cột | Ghi chú | Quy tắc |
|---|---|---|
| `google_sub`, `email` | Định danh Google. Đặt NULL khi xoá tài khoản | BR-ACC-03 |
| `display_name` | 2–30 ký tự; thành "Tài khoản đã xoá" khi xoá | BR-PROF-02 |
| `avatar_source`, `avatar_ref` | Nguồn ảnh và khoá file R2 / URL Google | BR-PROF-03 |
| `role` | Gán lúc đăng nhập: SA theo biến môi trường, Moderator theo `moderator_emails` | D-01 |
| `rules_accepted_at` | NULL = chưa qua form hồ sơ, chưa dùng được tính năng | BR-PROF-01, 07 |
| `display_name_changed_at` | Kiểm tra giới hạn đổi tên 30 ngày | BR-PROF-05 |
| `rename_required_at` | Khác NULL = bị yêu cầu đổi tên, phải đổi mới dùng tiếp | BR-PROF-06 |

**`user_private_profiles`**: SĐT, ngày sinh, địa chỉ tách **bảng riêng**, chỉ module admin đọc. Không bao giờ join vào truy vấn công khai. Xoá cả dòng khi xoá tài khoản (BR-PROF-09, D-42).

**`sessions`**: phiên đăng nhập lưu trong DB (cookie chỉ chứa token, DB lưu bản băm). Có `revoked_at` để huỷ tất cả phiên khi xoá tài khoản.

**`moderator_emails`**: email được cấp quyền Moderator, `added_by`, `revoked_at` (UC-26).

### Nội dung

**`posts`**

| Cột | Ghi chú | Quy tắc |
|---|---|---|
| `public_number` | Mã `#N`, cấp trong transaction duyệt bài, lấy từ bảng `counters` (D-75) | D-50 |
| `author_id` + `is_anonymous` | Theo D-71, có 3 lớp chặn ở tầng API | D-71 |
| `search_text` | Ứng dụng ghi bản bỏ dấu, chữ thường của nội dung; chỉ mục GIN trigram | D-69 |
| `status` | `PENDING`, `WITHDRAWN`, `REJECTED`, `PUBLISHED`, `HIDDEN` | post-lifecycle |
| `reviewed_by`, `reviewed_at`, `reject_reason_code`, `reject_note` | Kết quả duyệt / từ chối | BR-OWN-04 |
| `published_at` | Dùng sắp xếp kho bài | |
| `hidden_by_type`, `hidden_by`, `hidden_reason_code`, `hidden_note`, `hidden_at` | `AUTHOR` hoặc `MODERATION` | BR-HIDE, BR-OWN-08 |
| `withdrawn_at` | | BR-OWN-02 |
| `resubmitted_from_id` | Bài mới tạo từ nút "Gửi lại" | D-52 |

**`post_images`**: `uploader_id`, `post_id` (**NULL** khi mới tải lên, chưa gắn vào bài), `storage_key` (R2), `width`, `height`, `size_bytes`, `position` (1–4), `created_at`, `attached_at`. Ảnh được tải lên **trước** khi bài được tạo (D-82), nên `post_id` để trống cho tới lúc gửi bài; cron dọn ảnh chưa gắn quá 24 giờ (BR-MEDIA, D-81).

**`comments`**

| Cột | Ghi chú | Quy tắc |
|---|---|---|
| `parent_id` | Bình luận cha **để hiển thị**. Trả lời ở cấp 3 trở xuống vẫn gắn vào cha ở cấp 3 | D-41 |
| `reply_to_id` | Bình luận **thực sự được trả lời**, để hiện @tên (hoặc "@Ẩn danh") | BR-CMT-06 |
| `depth` | 1, 2 hoặc 3 | D-41 |
| `status` | `VISIBLE`, `PENDING`, `AUTO_HIDDEN`, `HIDDEN`, `REJECTED` | comment-lifecycle |
| `pending_reason_code` | Vì sao vào hàng chờ: từ nghi vấn / tài khoản mới / từng bị khoá | BR-CMT-02, 03 |
| `hidden_by_type`, `hidden_by`, `hidden_reason_code`, `hidden_at` | Quyết định dòng giữ chỗ "đã bị xoá" / "đã bị ẩn" | D-55 |

Bình luận **không** có cột lặp lại trạng thái của bài; việc ẩn theo bài được suy ra lúc đọc (D-47).

**`post_reactions`**, **`comment_reactions`**: khoá chính ghép (`post_id` hoặc `comment_id`, `user_id`), nên mỗi người chỉ có một cảm xúc trên mỗi bài / bình luận; đổi loại thì cập nhật `type` (BR-REACT-01, 02). Tách hai bảng thay vì một bảng chung có `target_type`, để giữ được khoá ngoại (D-78).

**`topics`**: mỗi bài tối đa một chủ đề (D-77). Cột `name`, `slug`, `sort_order`, `is_active`. Super Admin quản lý (UC-27).

### Kiểm duyệt

**`reports`**: `target_type` (`POST` / `COMMENT`), `target_id`, `reporter_id`, `reason_code` (BR-REP-01), `note`, `status` (`OPEN` / `RESOLVED`), `resolved_by`, `resolved_at`. **Ràng buộc duy nhất** (`target_type`, `target_id`, `reporter_id`) để một người chỉ báo cáo một lần, và đếm được "M người khác nhau" (BR-CMT-04).

**`blocks`**: `user_id`, `created_by`, `reason_code`, `note`, `starts_at`, `ends_at` (NULL = vĩnh viễn), `lifted_by`, `lifted_at`. `source_type` + `source_id` ghi nội dung đã dẫn tới lượt khoá, để Moderator thấy "Tác giả của một nội dung ẩn danh" thay vì tên (D-56). Đang khoá = chưa gỡ và (`ends_at` NULL hoặc còn hạn), tính lúc đọc.

**`identity_requests`**: `target_type` + `target_id`, `requester_id`, `reason_code`, `description`, `is_urgent`, `status` (`PENDING` / `APPROVED` / `REJECTED` / `EXPIRED` / `CANCELLED`), `decided_by`, `decided_at`, `decision_note`, `access_expires_at` (= lúc duyệt + 7 ngày), `alert_sent_at` (email khẩn đầu tiên đã gửi; trống thì cron gửi lại), `reminder_sent_at`. Chỉ mục duy nhất một phần: mỗi Moderator chỉ có một yêu cầu `PENDING` cho cùng nội dung.

**`account_deletion_requests`**: `user_id`, `hide_all_content`, `status` (`PENDING` / `DEFERRED` / `COMPLETED` / `CANCELLED`), `decided_by`, `decided_at`, `defer_reason` (BR-ACC-04, 05).

### Hệ thống

**`notifications`**: một dòng cho mỗi **nhóm** thông báo (BR-NOTI-03). Cột: `user_id`, `type`, `target_type`, `target_id`, `actor_count`, `payload` (jsonb, dữ liệu phụ như lý do kiểm duyệt), `read_at`, `updated_at` (thời điểm sự kiện mới nhất, dùng sắp xếp), `created_at`. Chỉ mục duy nhất (`user_id`, `type`, `target_type`, `target_id`) cho các loại được gộp. Giữ 90 ngày (D-70).

**`notification_actors`**: `notification_id`, `actor_id`, `is_anonymous`, `created_at`; khoá chính ghép (`notification_id`, `actor_id`). Lưu ai đã gây ra sự kiện để dựng câu "Minh, Lan và 10 người khác". Người ẩn danh được dựng thành "Ẩn danh" bằng hàm hiển thị tác giả chung (BR-NOTI-04, D-71).

**`post_notification_mutes`**: `user_id`, `post_id`, `created_at`; khoá chính ghép. Người đã tắt thông báo của bài (BR-NOTI-05).

**`settings`**: `key` (khoá chính), `value` (jsonb, kiểm tra bằng schema Zod theo từng khoá), `updated_by`, `updated_at`. Chứa nội quy, thông tin trường, ngưỡng chống spam, danh sách từ cấm / nghi vấn (D-70, D-43).

**`audit_logs`**: chỉ thêm. Một **trigger** trong database chặn mọi `UPDATE` / `DELETE` trên bảng này, kể cả khi code có lỗi (D-68). Ghi cả mỗi lần xem danh tính (BR-ANON-16). Số liệu minh bạch hằng tháng đếm từ đây (D-58).

**`counters`**: một dòng `post_public_number` để cấp `#N` không bị nhảy số (D-75).

## Chỉ mục chính

| Bảng | Chỉ mục | Phục vụ |
|---|---|---|
| `posts` | (`status`, `published_at` giảm dần) | Kho bài |
| `posts` | (`status`, `created_at`) | Hàng chờ, cũ nhất trước (BR-MOD-01) |
| `posts` | (`author_id`, `created_at`) | "Bài của tôi", đếm 24 giờ trượt (D-72) |
| `posts` | GIN trigram trên `search_text` | Tìm kiếm (D-69) |
| `post_images` | (`uploader_id`, `post_id`, `created_at`) | Đếm ảnh chưa gắn của một người; cron dọn ảnh |
| `comments` | (`post_id`, `parent_id`, `created_at`) | Hiện bình luận theo cây |
| `comments` | (`author_id`, `created_at`) | Giới hạn bình luận / phút |
| `comment_reactions` | (`comment_id`) | Đếm cảm xúc bình luận |
| `blocks` | (`user_id`, `lifted_at`, `ends_at`) | Kiểm tra đang bị khoá |
| `identity_requests` | (`status`, `created_at`) | Hàng chờ của SA, cron nhắc khẩn |
| `audit_logs` | (`target_type`, `target_id`), (`action`, `created_at`) | Tra nhật ký, đếm minh bạch |
| `notifications` | (`user_id`, `read_at`, `updated_at`) | Danh sách và số chưa đọc |
