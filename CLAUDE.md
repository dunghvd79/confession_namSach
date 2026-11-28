# Confession THPT

Website gửi confession cho một trường THPT. Dự án cá nhân, chủ dự án là Super Admin.

## Giai đoạn hiện tại: PHÂN TÍCH & THIẾT KẾ

- **Không viết code** cho tới khi người dùng nói rõ là bắt đầu code. Chưa có `backend/` hay `frontend/`.
- Vai trò của Claude: cùng phân tích, đặt câu hỏi, đề xuất có lý do, chỉ ra chỗ mâu thuẫn hoặc thiếu. Người dùng là người quyết định.
- Trao đổi bằng tiếng Việt.

## Tài liệu

Tất cả nằm trong [docs/](docs/). Bắt đầu từ [docs/README.md](docs/README.md).

Đầu mỗi phiên nên đọc:
1. [docs/project/decisions.md](docs/project/decisions.md): những gì đã chốt
2. [docs/project/open-questions.md](docs/project/open-questions.md): việc đang chờ chốt
3. [docs/project/overview.md](docs/project/overview.md): lộ trình, đang ở bước nào

## Quy ước khi cập nhật tài liệu

- Trạng thái: ✅ Đã chốt · ⏳ Đề xuất, chờ chốt · 🔜 Để sau
- Mã: `D-xx` quyết định, `Q-xx` câu hỏi mở, `BR-<NHÓM>-xx` quy tắc nghiệp vụ, `UC-xx` use case.
- Đề xuất của Claude luôn ghi ⏳, chỉ chuyển ✅ khi người dùng đồng ý rõ ràng.
- Khi chốt: thêm dòng vào `decisions.md`, cập nhật tài liệu liên quan, xoá câu hỏi khỏi `open-questions.md`.
- Quyết định bị thay đổi thì không xoá dòng cũ, ghi "Thay bởi D-xx".

## Công nghệ đã chốt

Monorepo npm workspaces: `apps/backend`, `apps/frontend` (gồm cả khu `/admin`), `packages/shared`. TypeScript toàn bộ, kiểm tra dữ liệu bằng Zod. Backend NestJS (modular monolith), frontend Next.js. Triển khai còn mở (Q-20, Q-21). Chi tiết: [docs/architecture/repo-structure.md](docs/architecture/repo-structure.md).

## Git

- Remote: `https://github.com/dunghvd79/confession_namSach.git`, tài khoản GitHub `dunghvd79`.
- Nhánh: `main`, nhánh làm việc `feat/...`, `fix/...`, `docs/...`, `chore/...`.
- Commit message theo Conventional Commits, **tiếng Anh**: `docs: add business rules for comments`.
- Chỉ commit / push khi người dùng yêu cầu.
- **Repo là public (D-43).** Không đưa lên repo những gì giúp lách hệ thống chống spam: ngưỡng, giới hạn, danh sách từ khoá. Ghi vào `docs/_private/` (đã gitignore). Khi code, các giá trị này nạp từ biến môi trường / database, không viết cứng.

## Những điểm cốt lõi dễ làm sai

- Ẩn danh là ẩn với **cả Moderator**. Chỉ Super Admin thấy người gửi; Moderator phải gửi yêu cầu để Super Admin duyệt (D-04).
- Không có xoá vĩnh viễn, chỉ ẩn (xoá mềm), và ẩn phải gõ chuỗi xác nhận (D-05, D-06).
- Đăng nhập chỉ bằng Google, không giới hạn tên miền email (D-01, D-02).
