# Vòng đời yêu cầu xem danh tính

> Trạng thái: ✅ đã chốt (D-57, D-58).
> Dựa trên: BR-ANON-03..14, D-04, D-14, D-30, D-44, hiến pháp nguyên tắc II.

## Sơ đồ trạng thái

```mermaid
stateDiagram-v2
    [*] --> PENDING: Moderator gửi yêu cầu (lý do + mô tả)
    PENDING --> APPROVED: Super Admin duyệt
    PENDING --> REJECTED: Super Admin từ chối
    PENDING --> EXPIRED: Quá 72 giờ chưa xử lý
    PENDING --> CANCELLED: Moderator tự huỷ
    APPROVED --> [*]
    REJECTED --> [*]
    EXPIRED --> [*]
    CANCELLED --> [*]
```

## Bảng chuyển trạng thái

| Từ | Sang | Ai làm | Điều kiện | Tác động kèm theo | Quy tắc |
|---|---|---|---|---|---|
| — | `PENDING` | Moderator | Nội dung (bài hoặc bình luận) là ẩn danh; chọn lý do theo danh mục, có mô tả; Moderator chưa có yêu cầu `PENDING` khác cho cùng nội dung | Lý do khẩn → gửi email ngay cho SA; ghi nhật ký | BR-ANON-03, 05, 09 |
| `PENDING` | `APPROVED` | Super Admin | Yêu cầu chưa quá 72h | Người yêu cầu xem được danh tính của **đúng nội dung đó**; ghi nhật ký | BR-ANON-04, 06, 07 |
| `PENDING` | `REJECTED` | Super Admin | Ghi chú lý do | Báo Moderator; ghi nhật ký | BR-ANON-04, 07 |
| `PENDING` | `EXPIRED` | Hệ thống | Quá 72h kể từ lúc tạo | Moderator gửi lại được | BR-ANON-11 |
| `PENDING` | `CANCELLED` | Moderator đã gửi | — | Ghi nhật ký | BR-ANON-16 |

Chuyển trạng thái dùng khoá dòng như bài viết (D-48), để Super Admin không duyệt trúng yêu cầu vừa hết hạn hay vừa bị huỷ.

## Cách xử lý theo thời gian (backend serverless, D-44)

| Việc | Cách làm |
|---|---|
| Hết hạn 72h | **Tính lúc đọc**: yêu cầu `PENDING` đã quá 72h được coi là `EXPIRED`, và mọi thao tác duyệt / từ chối đều bị chặn. Trạng thái được ghi lại thành `EXPIRED` ở lần đọc / ghi tiếp theo |
| Nhắc yêu cầu khẩn sau 1h | Cron GitHub Actions gọi một endpoint nội bộ (có khoá bí mật) khoảng 15 phút một lần; endpoint tìm yêu cầu khẩn quá 1h chưa nhắc → gửi email, đánh dấu đã nhắc |

## Bảo vệ thông tin

- Endpoint trả danh tính là endpoint **riêng**, chỉ trả khi người gọi là SA hoặc là Moderator có yêu cầu `APPROVED` cho đúng nội dung đó và còn trong hạn 7 ngày (BR-ANON-15). Mọi API khác không bao giờ trả định danh người gửi của nội dung ẩn danh (hiến pháp II).
- Mỗi lần mở xem danh tính đều ghi nhật ký.

## Đã chốt

- Được duyệt: Moderator xem trong **7 ngày**, chỉ thấy tên hiển thị + email (D-57).
- Moderator tự huỷ được yêu cầu đang chờ; SA từ chối phải ghi lý do; mỗi lần mở xem đều ghi nhật ký (D-57).
- Số liệu minh bạch hằng tháng = số yêu cầu được duyệt + số lần SA xem trực tiếp (D-58).
