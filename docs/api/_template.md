# Mẫu đặc tả một endpoint

Sao chép khối dưới đây vào file tài nguyên. Quy ước chung (response, lỗi, phân trang): xem [README.md](README.md), không chép lại.

````markdown
### <METHOD> <path>

| | |
|---|---|
| Mục đích | ... |
| Quyền | `xxx.yyy` (hoặc: Công khai / Đã đăng nhập) |
| Use case | UC-xx |
| Quy tắc | BR-..., D-... |
| Ghi nhật ký | Có: `ACTION_CODE` / Không |

**Request**

| Trường | Kiểu | Bắt buộc | Ràng buộc |
|---|---|---|---|
| ... | ... | ✓ | ... |

```json
{ }
```

**Response 2xx**

```json
{ "data": { } }
```

**Lỗi riêng của endpoint** (ngoài các lỗi chung)

| HTTP | `error.code` | Khi nào |
|---|---|---|
| ... | ... | ... |

**Xử lý**

1. ...

**Dữ liệu**: bảng / cột liên quan trong [erd.md](../database/erd.md).
````
