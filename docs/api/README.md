# API

> Chưa viết endpoint. Làm ở bước 5. Hướng tổ chức đã chốt (D-23).

## Cách tổ chức

```
docs/api/
├── README.md         ← quy ước chung, viết MỘT lần: base URL, cấu trúc response, mã lỗi, phân trang, đặt tên, xác thực
├── _template.md      ← mẫu một endpoint
├── auth.md  me.md  posts.md  comments.md  reactions.md  reports.md
├── notifications.md  uploads.md
└── moderation.md  identity-requests.md  blocks.md  admin.md  config.md  audit-logs.md
```

## Nguyên tắc

- Mỗi tài nguyên một file, chia theo nghiệp vụ.
- Quy ước chung chỉ viết ở file này, các file khác dẫn link về đây, không chép lại.
- Mỗi endpoint gồm: method + URL, quyền, bảng field (bắt buộc / ràng buộc), JSON mẫu, bảng lỗi theo mã HTTP, kiểm tra dữ liệu, xử lý, liên kết cột database, tham chiếu `UC-xx` / `BR-xxx`.
- Chỗ cần chọn thì trình bày phương án A1 / A2 kèm khuyến nghị, chốt xong ghi vào [decisions.md](../project/decisions.md).
- Ràng buộc field phải khớp với schema Zod trong `packages/shared`.

Tham khảo cách viết: repo job-platform, thư mục `docs/api-contract` (học mẫu endpoint, không học cách chia theo nhóm).
