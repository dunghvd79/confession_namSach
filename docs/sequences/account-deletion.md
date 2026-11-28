# Xoá tài khoản

> Trạng thái: ✅ đã chốt (D-63, D-64, D-65).
> Dựa trên: D-34, BR-ACC-01, D-39, D-42, hiến pháp nguyên tắc II và III.

## Phân biệt hai việc

| | Xoá **nội dung** | Xoá **tài khoản** |
|---|---|---|
| Là gì | Gỡ bài / bình luận | Xoá **dữ liệu cá nhân** của một người |
| Cách làm | Chỉ ẩn (xoá mềm), khôi phục được (D-05) | **Xoá thật** các trường cá nhân, không khôi phục được |
| Nội dung đã đăng | — | Giữ lại, tác giả hiện "Tài khoản đã xoá" (D-34) |

Hiến pháp nguyên tắc III ("không có xoá vĩnh viễn") đang nói về nội dung. Xoá tài khoản là quyền riêng tư của người dùng, nên hiến pháp v1.0.1 đã ghi rõ ngoại lệ này (D-64).

## Luồng

```mermaid
sequenceDiagram
    actor U as Người dùng
    participant W as Web
    actor SA as Super Admin
    U->>W: Bấm "Yêu cầu xoá tài khoản" (đang đăng nhập)
    W->>W: Tạo yêu cầu, ghi nhật ký
    W-->>SA: Thông báo trong trang admin
    SA->>W: Mở yêu cầu, xem cảnh báo vụ việc đang mở (nếu có)
    alt Tạm hoãn
        SA->>W: Ghi lý do tạm hoãn
        W-->>U: Thông báo đang tạm hoãn kèm lý do
    end
    SA->>W: Gõ email của tài khoản để xác nhận, bấm "Xoá tài khoản"
    W->>W: Xoá dữ liệu cá nhân, đổi tên thành "Tài khoản đã xoá", đăng xuất mọi phiên
    W->>W: Ghi nhật ký (không ghi lại email)
```

## Khi bấm "Xoá tài khoản", hệ thống làm gì

| Dữ liệu | Xử lý |
|---|---|
| Email, mã định danh Google | **Xoá** |
| Tên hiển thị | Đổi thành "Tài khoản đã xoá" |
| Ảnh đại diện | Xoá file trên R2, dùng ảnh mặc định |
| SĐT, ngày sinh, địa chỉ (tuỳ chọn) | **Xoá** |
| Phiên đăng nhập | Huỷ tất cả |
| Bài và bình luận đã đăng | Giữ nguyên trạng thái. Bài công khai hiện tác giả "Tài khoản đã xoá"; bài ẩn danh vẫn ẩn danh |
| Bài đang chờ duyệt | Chuyển sang `WITHDRAWN` |
| Cảm xúc đã thả | Giữ lại trong tổng số đếm |
| Thông báo | Xoá |
| Nhật ký thao tác | Giữ, nhưng chỉ ghi "Tài khoản đã xoá (#id)" |

Sau khi xoá, **không còn cách nào biết ai đã viết** các nội dung ẩn danh của tài khoản đó. Yêu cầu xem danh tính trên những nội dung này sẽ trả về "Tài khoản đã xoá".

## Đã chốt

- **Đăng nhập lại** bằng cùng tài khoản Google: tạo tài khoản mới hoàn toàn (BR-ACC-03). Không khôi phục, không cấm đăng ký lại, vì cả hai đều phải giữ mã Google. Người bị khoá có thể xoá rồi vào lại, nhưng tạo Gmail mới cũng làm được như vậy (D-17).
- **Ô "Ẩn luôn toàn bộ bài và bình luận của tôi"** (BR-ACC-04): tích thì mọi nội dung chuyển `HIDDEN` dạng `AUTHOR`; nội dung vẫn còn trong database, chỉ không ai đọc được.
- **Vụ việc đang mở** (BR-ACC-05): cảnh báo, SA chọn xoá ngay hoặc tạm hoãn có lý do và báo người yêu cầu. Không chặn tự động.
