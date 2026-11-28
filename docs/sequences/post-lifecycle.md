# Vòng đời bài viết

> Trạng thái: ✅ đã chốt (D-47 → D-53). 
> Dựa trên: BR-OWN, BR-HIDE, BR-MOD, BR-ANON, D-05, D-08, D-18, D-35.

## Sơ đồ trạng thái

```mermaid
stateDiagram-v2
    [*] --> PENDING: Người dùng gửi bài
    PENDING --> WITHDRAWN: Người gửi rút bài
    PENDING --> REJECTED: Moderator / SA từ chối (kèm lý do)
    PENDING --> PUBLISHED: Moderator / SA duyệt (không phải người gửi), cấp mã #N
    PUBLISHED --> HIDDEN: Moderator / SA ẩn (gõ mã bài + lý do)
    PUBLISHED --> HIDDEN: Người gửi tự ẩn
    HIDDEN --> PUBLISHED: Super Admin khôi phục
    WITHDRAWN --> [*]
    REJECTED --> [*]
```

## Các trạng thái

| Trạng thái | Tên hiển thị | Ai thấy bài | Ghi chú |
|---|---|---|---|
| `PENDING` | Chờ duyệt | Người gửi, Moderator, SA | Nằm trong hàng chờ |
| `WITHDRAWN` | Đã rút | Người gửi | Kết thúc |
| `REJECTED` | Bị từ chối | Người gửi (kèm lý do), Moderator, SA | Kết thúc. Có nút "Gửi lại" tạo bài mới điền sẵn nội dung |
| `PUBLISHED` | Đã đăng | Mọi người | Có mã công khai `#N` |
| `HIDDEN` | Đã ẩn | Người gửi (kèm lý do), Moderator, SA | Không còn trong kho bài. Bình luận ẩn theo |

`HIDDEN` lưu thêm **ai ẩn** (`AUTHOR` hoặc `MODERATION`), lý do và thời điểm.

## Bảng chuyển trạng thái

| Từ | Sang | Ai làm | Điều kiện | Tác động kèm theo | Quy tắc |
|---|---|---|---|---|---|
| — | `PENDING` | Người dùng đã đăng nhập | Không bị khoá; chưa vượt giới hạn **lần gửi** / ngày (tính cả bài đã rút); nội dung và ảnh hợp lệ | Xoá EXIF ảnh, thu nhỏ, chuyển webp | BR-BLOCK-02, 05, 06; BR-MEDIA |
| `PENDING` | `WITHDRAWN` | Người gửi | — | Rời hàng chờ | BR-OWN-02 |
| `PENDING` | `REJECTED` | Moderator, SA | Không phải bài của chính mình; bắt buộc lý do | Thông báo người gửi kèm lý do; ghi nhật ký | BR-OWN-04, 05 |
| `PENDING` | `PUBLISHED` | Moderator, SA | Không phải bài của chính mình; có thể gắn / đổi chủ đề | Cấp mã `#N`; thông báo người gửi; ghi nhật ký | BR-OWN-04, 05; BR-POST-01 |
| `PUBLISHED` | `HIDDEN` | Moderator, SA | Gõ đúng mã bài; bắt buộc lý do | Bình luận ẩn theo; thông báo người gửi; ghi nhật ký | BR-HIDE-02..06 |
| `PUBLISHED` | `HIDDEN` | Người gửi | Xác nhận | Bình luận ẩn theo | BR-OWN-03 |
| `HIDDEN` | `PUBLISHED` | Super Admin | Áp dụng cho cả bài người gửi tự ẩn | Bình luận hiện lại; ghi nhật ký | BR-HIDE-05, 06; BR-OWN-08 |

Không có chuyển trạng thái nào khác. Đặc biệt:
- Không sửa nội dung ở bất kỳ trạng thái nào (BR-OWN-06, D-15).
- Không xoá vĩnh viễn (D-05).
- Bài chờ duyệt không tự huỷ dù chờ lâu (BR-MOD-01).

## Quy tắc thiết kế

- **Ẩn bài không đổi trạng thái của bình luận** (D-47). Bình luận bị ẩn theo bài là do hệ thống *suy ra* từ trạng thái bài lúc đọc. Khôi phục bài thì bình luận trở lại đúng như cũ.
- **Chống xử lý trùng** (D-48, BR-MOD-02): mọi chuyển trạng thái chạy trong transaction, khoá dòng bài bằng `SELECT ... FOR UPDATE`, kiểm tra lại trạng thái hiện tại rồi mới cập nhật. Người thứ hai nhận thông báo "Bài đã được xử lý".
- **Người gửi bị khoá khi bài đang chờ** (D-49, BR-MOD-03): bài vẫn ở hàng chờ, Moderator tự quyết. Hàng chờ hiện nhãn "Người gửi đang bị khoá", không kèm tên, kể cả với bài ẩn danh (D-56).
- **Thứ tự hàng chờ**: bài cũ nhất lên đầu, hiện thời gian đã chờ (BR-MOD-01).
