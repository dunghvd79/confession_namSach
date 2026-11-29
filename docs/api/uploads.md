# API: Tải ảnh

> Trạng thái: ✅ đã chốt.
> Luồng tổng thể: [system-overview.md](../architecture/system-overview.md#1-luồng-tải-ảnh--d-82).

### POST /media

| | |
|---|---|
| Mục đích | Tải **một** ảnh cho bài sắp gửi |
| Quyền | `post.create` |
| Use case | UC-07 |
| Quy tắc | BR-MEDIA-01 → 07, D-20, D-82, hiến pháp II |
| Ghi nhật ký | Không (ảnh chưa thuộc bài nào) |

**Request**: `multipart/form-data`, một trường `file`.

| Kiểm tra | Giá trị |
|---|---|
| Kích thước file gửi lên | ≤ 4 MB (dưới giới hạn 4,5 MB của Vercel; trình duyệt đã thu nhỏ trước) |
| Định dạng thật | jpg / png / webp, xác định bằng **nội dung file** (magic bytes), không tin phần mở rộng hay `Content-Type` |
| Kích thước ảnh | Không quá một ngưỡng an toàn (ví dụ 50 MP) **trước khi** giải mã, chống "bom ảnh" làm cạn bộ nhớ |

**Response 201**

```json
{ "data": { "id": "0193…", "url": "https://…/media/0193….webp", "width": 1536, "height": 2048 } }
```

**Lỗi riêng**

| HTTP | `error.code` | Khi nào |
|---|---|---|
| 413 | `FILE_TOO_LARGE` | File > 4 MB |
| 400 | `UNSUPPORTED_IMAGE` | Không phải jpg / png / webp, hoặc hỏng không đọc được |
| 403 | `ACCOUNT_BLOCKED`, `PROFILE_INCOMPLETE`, `RENAME_REQUIRED` | Như `POST /posts` |
| 429 | `TOO_MANY_PENDING_IMAGES` | Đã có quá nhiều ảnh chưa gắn bài (BR-MEDIA-07) |

**Xử lý** bằng `sharp`

1. Xoay ảnh theo EXIF (`rotate()`) **trước**, nếu không ảnh chụp dọc sẽ bị nằm ngang.
2. Chuyển hệ màu sRGB.
3. Thu nhỏ nếu vượt ~4 megapixel, giữ tỉ lệ.
4. Xuất webp chất lượng ~90. Không giữ metadata (EXIF, GPS, tên thiết bị) (D-20).
5. Lưu lên R2 với tên là `id` mới; ghi `post_images` với `post_id = NULL`, `uploader_id`.

Ảnh **gốc** không bao giờ được ghi xuống đĩa hay R2: chỉ bản đã xử lý được lưu.

**Dữ liệu**: `post_images`.
