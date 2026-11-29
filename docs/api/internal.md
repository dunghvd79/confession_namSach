# API: Nội bộ (cron) và kiểm tra hệ thống

> Trạng thái: ✅ đã chốt.
> Quy ước chung: [README.md](README.md). Cron: cron-job.org (D-81).

## Bảo vệ endpoint cron

- Đường dẫn `/api/v1/internal/cron/*`, chỉ nhận `POST`.
- Header `X-Cron-Secret` so với biến môi trường `CRON_SECRET` bằng phép so sánh **thời gian hằng định** (không để lộ độ dài khớp qua thời gian phản hồi). Sai → `404` (không xác nhận endpoint tồn tại).
- Mỗi lần chạy xử lý **có giới hạn số bản ghi**, để luôn xong trong thời gian cho phép của function; còn sót thì lần sau làm tiếp.
- Chạy trùng hoặc chạy trễ đều an toàn (idempotent).

### POST /internal/cron/urgent-reminders

| | |
|---|---|
| Lịch | 15 phút một lần |
| Quy tắc | BR-ANON-09, 12, D-81 |

1. Yêu cầu **khẩn**, `PENDING`, chưa quá 72 giờ, `alert_sent_at` trống (email đầu tiên từng gửi lỗi) → gửi email cảnh báo, ghi `alert_sent_at`.
2. Yêu cầu khẩn, `PENDING`, tạo hơn 1 giờ, `reminder_sent_at` trống → gửi email nhắc, ghi `reminder_sent_at`.
3. Gửi email **trước**, ghi cột **sau**: nếu hai lần chạy chồng nhau thì có thể gửi trùng một email, nhưng không bao giờ bỏ sót cảnh báo.

Response `{ "data": { "alerts": 0, "reminders": 1 } }`. Nhật ký: `actor = SYSTEM`.

### POST /internal/cron/cleanup

| | |
|---|---|
| Lịch | Mỗi ngày một lần, khoảng 3 giờ sáng giờ Việt Nam |
| Quy tắc | D-70, D-81 |

| Việc | Điều kiện |
|---|---|
| Xoá thông báo | `updated_at` cũ hơn 90 ngày |
| Xoá phiên | Đã hết hạn hoặc đã huỷ |
| Xoá ảnh không gắn bài | `post_id` trống, tải lên quá 24 giờ: xoá file R2 trước, xoá dòng sau |
| Xoá ảnh đại diện mồ côi | File R2 không còn ai dùng (ví dụ lỗi lúc xoá tài khoản) |
| Chốt trạng thái hết hạn | Yêu cầu xem danh tính `PENDING` quá 72 giờ → ghi hẳn thành `EXPIRED` (đọc thì vốn đã coi là hết hạn) |

Response: số bản ghi đã xử lý của từng việc.

---

### GET /health

| | |
|---|---|
| Quyền | Công khai |

Trả `200` `{ "data": { "status": "ok" } }` khi backend chạy và kết nối được database. Không trả phiên bản, cấu hình hay thông tin nội bộ nào. Dùng cho cron-job.org hoặc dịch vụ theo dõi để biết hệ thống còn sống.
