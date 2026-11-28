# Vòng đời bình luận

> Trạng thái: ✅ đã chốt (D-47, D-54, D-55).
> Dựa trên: BR-CMT, BR-HIDE, BR-BLOCK, D-16, D-33, D-41.

## Sơ đồ trạng thái

```mermaid
stateDiagram-v2
    [*] --> VISIBLE: Gửi bình luận (bình thường)
    [*] --> PENDING: Gửi bình luận (dính từ nghi vấn / tài khoản mới / từng bị khoá)
    PENDING --> VISIBLE: Moderator / SA duyệt
    PENDING --> REJECTED: Moderator / SA từ chối
    VISIBLE --> AUTO_HIDDEN: Đủ M báo cáo từ M người khác nhau
    AUTO_HIDDEN --> VISIBLE: Moderator xem xét, giữ lại
    AUTO_HIDDEN --> HIDDEN: Moderator xem xét, ẩn (gõ XÁC NHẬN + lý do)
    VISIBLE --> HIDDEN: Moderator / SA ẩn (gõ XÁC NHẬN + lý do)
    VISIBLE --> HIDDEN: Người viết tự ẩn
    HIDDEN --> VISIBLE: Super Admin khôi phục
    REJECTED --> [*]
```

Bình luận chứa **từ cấm** bị chặn ngay lúc gửi, không được tạo ra, nên không có trong sơ đồ (BR-CMT-02).

## Các trạng thái

| Trạng thái | Ai thấy | Ghi chú |
|---|---|---|
| `VISIBLE` | Mọi người (nếu bài đang `PUBLISHED`) | |
| `PENDING` | Người viết, Moderator, SA | Người viết thấy nhãn "Đang chờ duyệt" |
| `AUTO_HIDDEN` | Người viết, Moderator, SA | Tự ẩn tạm do báo cáo, chờ Moderator xem |
| `HIDDEN` | Người viết, Moderator, SA | Lưu ai ẩn (`AUTHOR` / `MODERATION`) và lý do |
| `REJECTED` | Người viết, Moderator, SA | Kết thúc |

**Hiển thị phụ thuộc bài:** bài không ở `PUBLISHED` thì không bình luận nào của bài hiện ra, bất kể trạng thái riêng của bình luận (D-47).

## Bình luận bị ẩn nhưng có trả lời (D-55)

Trả lời bên dưới **vẫn hiện**. Chỗ của bình luận gốc hiện một dòng giữ chỗ, không có nội dung và tên người viết:

| Ai ẩn | Dòng giữ chỗ |
|---|---|
| Người viết tự ẩn | "Bình luận đã bị xoá" |
| Moderator / SA, hoặc tự ẩn do báo cáo | "Bình luận đã bị ẩn" |

Bình luận bị ẩn mà không có trả lời thì không hiện gì.

## Điều kiện khi gửi

| Kiểm tra | Kết quả nếu không đạt | Quy tắc |
|---|---|---|
| Bài đang `PUBLISHED` | Không cho bình luận | |
| Người gửi không bị khoá | Chặn, hiện lý do và thời hạn khoá | BR-BLOCK-02, 04 |
| Chưa vượt giới hạn bình luận / phút | Chặn tạm | BR-BLOCK-05 |
| Không chứa từ cấm | Chặn, yêu cầu sửa | BR-CMT-02 |
| Có từ nghi vấn, hoặc tài khoản mới, hoặc từng bị khoá | Tạo ở trạng thái `PENDING` | BR-CMT-02, 03 |
| Trả lời ở cấp > 3 | Xếp ở cấp 3, kèm @tên người được trả lời | BR-CMT-06 |

Chuyển trạng thái bình luận dùng cùng cơ chế khoá dòng như bài viết (D-48).
