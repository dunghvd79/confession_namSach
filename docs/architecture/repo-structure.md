# Cấu trúc mã nguồn

> Trạng thái: đang thiết kế, **chưa tạo thư mục nào**.

## Hai khái niệm hay bị nhầm

| Khái niệm | Trả lời câu hỏi | Lựa chọn của dự án |
|---|---|---|
| **Monorepo / Polyrepo** | Mã nguồn để ở một repo hay nhiều repo? | **Monorepo**: một repo, nhiều app, dùng npm workspaces |
| **Monolith / Microservices** | Backend chạy thành một tiến trình hay nhiều dịch vụ? | **Modular monolith** ✅ D-27 |

Hai trục này độc lập với nhau.

## Đã chốt

| Mã | Nội dung |
|---|---|
| D-21 | Không tách admin thành app riêng. Một frontend duy nhất, khu `/admin` tải riêng khi cần (lazy load) |
| D-22 | Có `packages/shared` chứa mã dùng chung giữa backend và frontend |
| D-24 | Tên app: `apps/backend`, `apps/frontend` |
| D-25 | Toàn bộ dự án dùng TypeScript |
| D-26 | Kiểm tra dữ liệu bằng Zod, schema đặt trong `packages/shared` |

## Kiến trúc backend: modular monolith ✅ D-27

Một backend, một lần triển khai, chung một database. Bên trong chia module theo nghiệp vụ:

| Module | Phụ trách |
|---|---|
| `auth` | Đăng nhập Google, phiên đăng nhập, gán role theo email |
| `users` | Hồ sơ hiển thị, "Bài của tôi" |
| `posts` | Gửi, rút, ẩn bài, đọc / tìm kiếm / lọc |
| `comments` | Bình luận, mô hình lai |
| `reactions` | Thả cảm xúc |
| `reports` | Báo cáo vi phạm |
| `moderation` | Hàng chờ, duyệt / từ chối, ẩn, khôi phục, yêu cầu xem danh tính |
| `blocks` | Khoá / gỡ khoá, giới hạn tự động |
| `notifications` | Thông báo trong web, email khẩn |
| `media` | Tải ảnh, xoá EXIF |
| `admin` | Quản lý Moderator, cấu hình, nhật ký thao tác, thống kê |

Quy tắc giữ cho các module không dính chặt vào nhau:
- Module khác chỉ gọi vào một module qua phần nó công khai (service), không đọc thẳng bảng của module khác.
- Việc dùng chung cho mọi module (ghi nhật ký, kiểm tra quyền, xử lý lỗi) đặt ở `common/`.

## Framework ✅ D-28, D-29

| Phần | Lựa chọn | Hệ quả cần nhớ |
|---|---|---|
| Backend | **NestJS** | Bảng module ở trên ánh xạ thẳng thành Nest module. Kiểm tra dữ liệu bằng Zod qua một `ZodValidationPipe` (tự viết hoặc dùng thư viện cầu nối), không dùng class-validator. Phân quyền theo role bằng Guard |
| Frontend | **Next.js** | Có hai server (Next + Nest). Cách đăng nhập và cookie giữa hai bên: Q-21. Được thêm xem trước link khi chia sẻ bài và SEO |

Phương án đã cân nhắc nhưng không chọn: Express 5 (đã quen, nhẹ hơn), React + Vite (một server, triển khai tĩnh).

## Triển khai ⏳ Q-20

Đã biết (kiểm tra 28/11/2026, cần xem lại khi triển khai):
- Next.js chạy được trên Cloudflare Workers qua adapter OpenNext. Gói miễn phí giới hạn **10ms CPU mỗi request** (thời gian chờ mạng không tính), 100.000 request / ngày; adapter chưa tới bản 1.0.
- NestJS **không** có hướng dẫn chính thức để chạy trên Cloudflare Workers, cần nơi chạy Node riêng.

## `packages/shared` chứa gì

| Nên có | Không được có |
|---|---|
| Hằng số: role, trạng thái bài / bình luận, danh mục lý do (ẩn, từ chối, xem danh tính, khoá), mốc thời gian khoá | Truy cập database, ORM |
| Schema Zod: tên hiển thị, nội dung bài, giới hạn ảnh... | Component giao diện |
| Kiểu dữ liệu request / response (suy ra từ schema Zod) | Biến môi trường, khoá bí mật |
| Hàm kiểm tra quyền thuần (để frontend ẩn / hiện nút; backend vẫn là nơi quyết định cuối) | Logic nghiệp vụ cần database |

## Cây thư mục

```
confession_NamSach/
├── apps/
│   ├── backend/          # modular monolith
│   └── frontend/         # trang người dùng + /admin
├── packages/
│   └── shared/
├── docs/
├── CLAUDE.md
├── package.json          # npm workspaces
└── .gitignore
```
