# Hiến pháp dự án Confession THPT

## Core Principles

### I. Tài liệu là nguồn sự thật

- Quy tắc nghiệp vụ nằm trong `docs/`: quyết định `D-xx` ở `docs/project/decisions.md`, quy tắc
  `BR-xxx` ở `docs/requirements/business-rules.md`, use case `UC-xx` ở `docs/use-cases/`.
- Spec, plan, tasks của từng tính năng (`specs/`) PHẢI dẫn chiếu theo mã `BR-xxx` / `UC-xx` / `D-xx`,
  KHÔNG chép lại nội dung quy tắc.
- Quyết định nghiệp vụ mới phát sinh khi specify / clarify / plan PHẢI được ghi vào
  `docs/project/decisions.md` trước khi dùng. Câu chưa chốt ghi vào `open-questions.md`.
- Khi spec mâu thuẫn với `docs/`, `docs/` thắng cho đến khi có quyết định mới thay thế.

Lý do: tránh hai nơi cùng mô tả một quy tắc rồi lệch nhau.

### II. Ẩn danh và quyền riêng tư (KHÔNG THOẢ HIỆP)

- Bài và bình luận ẩn danh PHẢI hiện "Ẩn danh" với mọi người xem, **kể cả Moderator** (D-04).
- Danh tính người gửi ẩn danh chỉ lộ cho: Super Admin, hoặc Moderator có yêu cầu đã được Super Admin
  duyệt, và chỉ với đúng bài / bình luận đó (BR-ANON-03..06).
- Mọi lần yêu cầu, duyệt, từ chối và mọi lần Super Admin xem danh tính PHẢI ghi nhật ký (BR-ANON-07).
- API trả về cho client KHÔNG ĐƯỢC chứa định danh người gửi của nội dung ẩn danh, trừ hai trường
  hợp được phép ở trên. Thao tác lên "tác giả của bài này" (ẩn, khoá) chạy phía server mà không
  trả danh tính về (BR-ANON-08).
- Dữ liệu cá nhân tối thiểu: bắt buộc chỉ email, tên hiển thị, ảnh đại diện. SĐT, ngày sinh, địa chỉ
  là tuỳ chọn và chỉ Super Admin xem được (D-39, D-42).
- Ảnh tải lên PHẢI được xoá metadata (EXIF / GPS) trước khi lưu (D-20).

Lý do: người dùng chủ yếu là học sinh, phần lớn chưa đủ 18 tuổi. Lộ danh tính hay vị trí của các
em là rủi ro nghiêm trọng nhất của hệ thống.

### III. Kiểm duyệt an toàn và truy vết được

- Không có xoá vĩnh viễn **nội dung**. Gỡ nội dung = ẩn (xoá mềm); chỉ Super Admin khôi phục (D-05).
- Ngoại lệ duy nhất: khi xoá tài khoản theo yêu cầu của chủ tài khoản, **dữ liệu cá nhân** (email,
  mã Google, ảnh, các trường tuỳ chọn) được xoá thật và không khôi phục; nội dung đã đăng vẫn giữ
  (D-63, D-64, BR-ACC-01).
- Thao tác ẩn PHẢI có xác nhận bằng chuỗi gõ lại (bài: mã bài; bình luận: `XÁC NHẬN`) và lý do
  theo danh mục (D-06, D-35).
- Khoá tài khoản PHẢI có lý do và thời hạn theo quyền của người khoá (D-07, D-17).
- Không ai tự duyệt bài của chính mình (D-18).
- Mọi thao tác kiểm duyệt (duyệt, từ chối, ẩn, khôi phục, khoá, gỡ khoá) PHẢI ghi nhật ký.
- Backend là nơi quyết định quyền. Frontend chỉ ẩn / hiện nút cho tiện, không thay cho kiểm tra phía
  server.

Lý do: nội dung confession dễ gây tranh cãi; mọi quyết định kiểm duyệt phải đảo ngược được và
giải thích được.

### IV. Repo public: không lộ bí mật, không lộ ngưỡng

- KHÔNG commit bí mật: biến môi trường, khoá API, file `.env` (chỉ `.env.example`).
- KHÔNG viết cứng vào mã nguồn hay tài liệu công khai những gì giúp lách hệ thống chống spam:
  ngưỡng, giới hạn tần suất, danh sách từ khoá cấm / nghi vấn. Các giá trị này nạp từ biến môi
  trường hoặc database do Super Admin cấu hình (D-36, D-43).
- Ghi chú thiết kế nhạy cảm để trong `docs/_private/` (đã gitignore).

Lý do: repo để public; ai đọc được ngưỡng sẽ biết cách lách.

### V. Test trước (KHÔNG THOẢ HIỆP)

- Mã chạy thật chỉ được viết sau khi đã có test thất bại cho nó (skill `test-driven-development`).
- Sửa bug bắt đầu bằng tìm nguyên nhân gốc và một test tái hiện lỗi (skill `systematic-debugging`).
- Không được báo "xong", commit hay tạo PR khi chưa chạy lệnh kiểm chứng và đọc kết quả
  (skill `verification-before-completion`).
- Ưu tiên kiểm thử các quy tắc ở Nguyên tắc II và III: phân quyền, ẩn danh, nhật ký.

Lý do: lỗi phân quyền hay lộ danh tính không thể sửa sau khi đã xảy ra.

### VI. Đơn giản, đúng phạm vi MVP

- Chỉ xây những gì thuộc MVP trong `docs/project/overview.md`. Mục đánh dấu 🔜 KHÔNG được làm
  khi chưa có quyết định đưa vào phạm vi.
- Không thêm tầng trừu tượng, dịch vụ hay thư viện khi chưa có nhu cầu cụ thể (YAGNI).
- Mọi độ phức tạp vượt quá các ràng buộc dưới đây PHẢI được nêu lý do trong plan.

Lý do: dự án một người làm, chạy bằng gói miễn phí.

## Ràng buộc kỹ thuật và triển khai

- **Monorepo npm workspaces**: `apps/backend`, `apps/frontend`, `packages/shared` (D-22, D-24).
- **TypeScript** cho toàn bộ dự án (D-25).
- **Backend: NestJS, modular monolith** (D-27, D-28). Mỗi module nghiệp vụ là một Nest module;
  module khác chỉ gọi qua service công khai, không đọc thẳng bảng của module khác. Việc dùng chung
  (nhật ký, kiểm tra quyền, xử lý lỗi) đặt ở `common/`. Phân quyền theo role bằng Guard.
- **Kiểm tra dữ liệu bằng Zod** (D-26), schema đặt trong `packages/shared`, dùng ở backend qua
  `ZodValidationPipe`; không dùng class-validator.
- **`packages/shared`** chỉ chứa hằng số, schema Zod, kiểu dữ liệu, hàm kiểm tra quyền thuần.
  KHÔNG chứa truy cập database, component giao diện, biến môi trường hay bí mật.
- **Frontend: Next.js**, gồm cả khu `/admin` tải riêng khi cần; không tách app admin (D-21, D-29).
- **Đăng nhập**: chỉ Google; NestJS cấp cookie phiên httpOnly; Next.js chuyển tiếp `/api/*` sang
  NestJS để trình duyệt chỉ thấy một tên miền (D-01, D-38).
- **Triển khai 0 đồng** (D-37, D-44): Vercel (Next.js + NestJS serverless), Neon PostgreSQL,
  Cloudflare R2 cho ảnh, Resend cho email.
  - Backend serverless: KHÔNG dựa vào bộ hẹn giờ hay tiến trình chạy nền. Quy tắc theo thời gian
    (hết hạn yêu cầu, hết hạn khoá) PHẢI được đánh giá khi có request; việc chủ động gửi (email
    nhắc) chạy bằng cron bên ngoài.
  - Không lưu file trên ổ đĩa của server; ảnh lưu ở R2.

## Quy trình phát triển

- Thiết kế mức toàn hệ thống làm trong `docs/`. Mỗi tính năng khi code đi theo Spec Kit:
  specify → clarify → plan → tasks → analyze → implement → converge.
- Nhánh: `main` cùng các nhánh `feat/...`, `fix/...`, `docs/...`, `chore/...` (D-40).
- Commit message theo Conventional Commits, viết bằng tiếng Anh (D-40).
- Kết thúc một nhánh dùng skill `finishing-a-development-branch`; nhận review dùng skill
  `receiving-code-review`.
- Mỗi plan PHẢI có mục kiểm tra tuân thủ hiến pháp (Constitution Check) trước khi sang tasks.

## Governance

- Hiến pháp này đứng trên các thói quen làm việc khác của dự án; mâu thuẫn thì hiến pháp thắng,
  trừ quy tắc nghiệp vụ, nơi `docs/` là nguồn sự thật (Nguyên tắc I).
- Sửa đổi hiến pháp PHẢI kèm một quyết định mới trong `docs/project/decisions.md` và cập nhật
  phiên bản theo semantic versioning:
  - MAJOR: bỏ hoặc định nghĩa lại một nguyên tắc.
  - MINOR: thêm nguyên tắc / mục, hoặc mở rộng đáng kể.
  - PATCH: làm rõ câu chữ, sửa lỗi chính tả.
- `/speckit-analyze` và mọi review PHẢI kiểm tra tuân thủ các nguyên tắc trên; vi phạm Nguyên tắc
  II, III, IV hoặc V là lỗi chặn.
- Hướng dẫn làm việc hằng ngày cho agent: `CLAUDE.md`.

**Version**: 1.0.1 | **Ratified**: 2026-11-28 | **Last Amended**: 2026-11-28
