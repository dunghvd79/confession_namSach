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
4. [docs/project/lessons-learned.md](docs/project/lessons-learned.md): **các lỗi hay gặp**. Chạy checklist ở đầu file trước khi chốt quy tắc, bảng, endpoint hay spec. Phát hiện lỗi mới có khả năng lặp lại thì thêm mục `L-xx`

## Quy ước khi cập nhật tài liệu

- Trạng thái: ✅ Đã chốt · ⏳ Đề xuất, chờ chốt · 🔜 Để sau
- Mã: `D-xx` quyết định, `Q-xx` câu hỏi mở, `BR-<NHÓM>-xx` quy tắc nghiệp vụ, `UC-xx` use case.
- Đề xuất của Claude luôn ghi ⏳, chỉ chuyển ✅ khi người dùng đồng ý rõ ràng.
- Khi chốt: thêm dòng vào `decisions.md`, cập nhật tài liệu liên quan, xoá câu hỏi khỏi `open-questions.md`.
- Quyết định bị thay đổi thì không xoá dòng cũ, ghi "Thay bởi D-xx".

## Công nghệ đã chốt

Monorepo npm workspaces: `apps/backend`, `apps/frontend` (gồm cả khu `/admin`), `packages/shared`. TypeScript toàn bộ, kiểm tra dữ liệu bằng Zod. Backend NestJS (modular monolith), frontend Next.js, ORM Drizzle. Triển khai: Vercel + Neon + R2 + Resend (D-44); NestJS lo đăng nhập, Next.js chuyển tiếp `/api/*` (D-38). Chi tiết: [docs/architecture/repo-structure.md](docs/architecture/repo-structure.md).

## Skill và quy trình (D-45)

| Công cụ | Dùng khi | Ghi ra đâu |
|---|---|---|
| `docs/` (D / Q / BR / UC) | Phân tích, thiết kế mức **toàn hệ thống**. Là nguồn sự thật về nghiệp vụ | `docs/` |
| **Spec Kit** `/speckit-*` | Giai đoạn code, **mỗi tính năng một vòng**: constitution (một lần) → specify → clarify → plan → tasks → analyze → implement → converge | `.specify/`, `specs/NNN-ten-tinh-nang/` |
| Superpowers: `test-driven-development` | Trong `/speckit-implement`: viết test trước, thấy fail rồi mới code | |
| Superpowers: `systematic-debugging` | Gặp bug, test fail: tìm nguyên nhân gốc trước khi sửa | |
| Superpowers: `verification-before-completion` | Trước khi báo "xong", commit, tạo PR: phải chạy lệnh kiểm chứng | |
| Superpowers: `receiving-code-review` | Khi nhận góp ý review | |
| Superpowers: `finishing-a-development-branch` | Xong một nhánh: chọn merge / PR / giữ lại | |
| `unslop` (plugin) | Làm đẹp giao diện, bỏ dấu vết "AI làm" | |

Quy tắc phối hợp:
- Spec của một tính năng phải **dẫn chiếu** `BR-xxx` / `UC-xx` trong `docs/`, không chép lại quy tắc. Nếu lúc specify / clarify phát sinh quyết định mới về nghiệp vụ thì ghi vào `docs/project/decisions.md`.
- Không cài các skill Superpowers trùng vai trò với Spec Kit (brainstorming, writing-plans, executing-plans, subagent-driven-development, using-superpowers). Danh sách và giấy phép: `.claude/skills/THIRD_PARTY_NOTICES.md`.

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
