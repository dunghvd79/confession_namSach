# Nhật ký quyết định

Ghi theo thứ tự thời gian. Khi một quyết định bị thay đổi, không xoá dòng cũ mà đánh dấu "Thay bởi D-xx".

| Mã | Ngày | Quyết định | Trạng thái | Chi tiết |
|---|---|---|---|---|
| D-01 | 28/11/2026 | Toàn hệ thống đăng nhập bằng Google, không có đăng ký bằng mật khẩu | ✅ | [actors](../requirements/actors-and-permissions.md#4-xác-thực) |
| D-02 | 28/11/2026 | Không giới hạn tên miền email, trước mắt chấp nhận người ngoài trường đăng nhập | ✅ | Q-01 (đổi tên role) |
| D-03 | 28/11/2026 | Ẩn danh là tuỳ chọn, áp dụng cho cả bài viết và bình luận | ✅ | BR-ANON |
| D-04 | 28/11/2026 | Moderator **không** thấy người gửi ẩn danh. Muốn xem phải gửi yêu cầu (menu ⋯) và Super Admin duyệt | ✅ | BR-ANON-03..07 |
| D-05 | 28/11/2026 | Moderator và Super Admin chỉ được **ẩn** (xoá mềm). Chưa có xoá vĩnh viễn | ✅ | BR-HIDE |
| D-06 | 28/11/2026 | Thao tác ẩn phải xác nhận bằng cách gõ lại một chuỗi, chống bấm nhầm | ✅ | BR-HIDE-02 |
| D-07 | 28/11/2026 | Moderator được khoá tạm (tối đa 24 giờ), Super Admin khoá dài hạn hoặc vĩnh viễn | ✅ | BR-BLOCK |
| D-08 | 28/11/2026 | Người gửi được rút bài đang chờ duyệt, ẩn (xoá mềm) bài đã đăng của mình, nhận thông báo và lý do khi bị từ chối | ✅ | BR-OWN |
| D-09 | 28/11/2026 | Sau lần đầu đăng nhập Google, người dùng điền form hồ sơ hiển thị | ✅ | BR-PROF |
| D-10 | 28/11/2026 | Bài viết có thể kèm ảnh hoặc không, tuỳ người dùng | ✅ | BR-MEDIA |
| D-11 | 28/11/2026 | Có bình luận ngay từ MVP | ✅ | BR-CMT |
| D-12 | 28/11/2026 | Xác thực lớp (gửi thông tin, Super Admin duyệt, gắn tag lớp) để sau | 🔜 | overview |
| D-13 | 28/11/2026 | Facebook Page, Scheduler, AI Moderation để sau | 🔜 | overview |
| D-14 | 28/11/2026 | Xem danh tính: lý do theo danh mục; chỉ người yêu cầu thấy, đúng bài đó; ghi nhật ký mọi thao tác; thao tác thường ngày không cần lộ danh tính; trường hợp khẩn báo ngay cho Super Admin | ✅ | BR-ANON-05..09 |
| D-15 | 28/11/2026 | MVP **không có** Moderator chỉnh sửa bài. Bài cần sửa thì từ chối kèm lý do. Tính năng sửa để sau | 🔜 | BR-EDIT |
| D-16 | 28/11/2026 | Bình luận theo mô hình lai: hiện ngay; từ khoá cấm / nghi vấn; tài khoản mới hoặc từng bị khoá vào hàng chờ; nhiều báo cáo thì tự ẩn tạm | ✅ | BR-CMT |
| D-17 | 28/11/2026 | Khoá = chặn tương tác, không chặn đăng nhập. Moderator 1h / 24h; Super Admin 3 / 7 / 30 ngày / vĩnh viễn. Có giới hạn tự động | ✅ | BR-BLOCK |
| D-18 | 28/11/2026 | "Bài của tôi" dành cho mọi người gửi bài. Không ai tự duyệt bài của mình | ✅ | BR-OWN |
| D-19 | 28/11/2026 | Đổi role `STUDENT` thành `USER`. "Đã xác thực lớp" sau này là thuộc tính tài khoản, không phải role | ✅ | actors |
| D-20 | 28/11/2026 | Xoá metadata (EXIF / GPS) của ảnh khi tải lên | ✅ | BR-MEDIA-03 |
| D-21 | 28/11/2026 | Không tách admin thành app riêng: một frontend, khu `/admin` tải riêng khi cần | ✅ | [repo-structure](../architecture/repo-structure.md) |
| D-22 | 28/11/2026 | Monorepo có `packages/shared` cho mã dùng chung backend / frontend | ✅ | [repo-structure](../architecture/repo-structure.md) |
| D-23 | 28/11/2026 | Tài liệu API: mỗi tài nguyên một file, quy ước chung viết một lần trong `docs/api/README.md`, có `_template.md`, mỗi endpoint tham chiếu UC / BR | ✅ | [api](../api/README.md) |
| D-24 | 28/11/2026 | Tên thư mục app: `apps/backend`, `apps/frontend` | ✅ | [repo-structure](../architecture/repo-structure.md) |
| D-25 | 28/11/2026 | Toàn bộ dự án dùng TypeScript | ✅ | [repo-structure](../architecture/repo-structure.md) |
| D-26 | 28/11/2026 | Thư viện kiểm tra dữ liệu dùng chung: Zod | ✅ | [repo-structure](../architecture/repo-structure.md) |
| D-27 | 28/11/2026 | Kiến trúc backend: modular monolith | ✅ | [repo-structure](../architecture/repo-structure.md) |
| D-28 | 28/11/2026 | Framework backend: NestJS (mỗi module nghiệp vụ là một Nest module) | ✅ | [repo-structure](../architecture/repo-structure.md) |
| D-29 | 28/11/2026 | Framework frontend: Next.js | ✅ | [repo-structure](../architecture/repo-structure.md) |
| D-30 | 28/11/2026 | Xem danh tính: không báo người gửi, công khai số lần xem mỗi tháng; yêu cầu tự huỷ sau 72h; khẩn thì nhắc lại sau 1h; báo khẩn qua email | ✅ | BR-ANON-09..13 |
| D-31 | 28/11/2026 | Ảnh: tối đa 4, ≤ 5MB, jpg/png/webp; thu nhỏ 1920px, chuyển webp; duyệt cùng bài; bình luận không có ảnh (**giới hạn dung lượng và kích thước thay bởi D-82**) | ✅ | BR-MEDIA |
| D-32 | 28/11/2026 | Form hồ sơ: tên 2–30 ký tự không cần duy nhất, ảnh đại diện, đồng ý nội quy, đổi tên 1 lần / 30 ngày, Moderator yêu cầu đổi tên được | ✅ | BR-PROF |
| D-33 | 28/11/2026 | Bình luận trả lời lồng nhiều cấp như Facebook | ✅ | BR-CMT-06, Q-22 |
| D-34 | 28/11/2026 | Không có xoá vĩnh viễn; muốn xoá tài khoản thì liên hệ Super Admin xử lý thủ công | ✅ | BR-ACC |
| D-35 | 28/11/2026 | Ẩn bài gõ mã bài, ẩn bình luận gõ `XÁC NHẬN`; bắt buộc lý do; ẩn bài kéo theo bình luận; người gửi không sửa bài, muốn sửa thì rút và gửi lại | ✅ | BR-HIDE, BR-OWN-06 |
| D-36 | 28/11/2026 | Đã chốt giá trị mặc định cho các ngưỡng chống spam. Vì repo public, giá trị không ghi ở đây mà lưu trong `docs/_private/` (không đưa lên git); khi code thì nạp từ cấu hình, không viết cứng | ✅ | BR-CMT, BR-BLOCK-05 |
| D-37 | 28/11/2026 | Triển khai: chi phí 0 đồng, dùng tên miền phụ miễn phí của nhà cung cấp | ✅ | Q-20 |
| D-38 | 28/11/2026 | NestJS lo đăng nhập Google và cấp cookie httpOnly; Next.js chuyển tiếp `/api/*` sang NestJS (một tên miền, không CORS) | ✅ | repo-structure |
| D-39 | 28/11/2026 | Dữ liệu cá nhân: bắt buộc chỉ email, tên hiển thị, ảnh. SĐT, ngày sinh, địa chỉ là tuỳ chọn | ✅ | BR-PROF-08, Q-23 |
| D-40 | 28/11/2026 | Git: repo GitHub `dunghvd79/confession_namSach`, nhánh `main` + `feat/...`, `fix/...`, `docs/...`; commit theo Conventional Commits, tiếng Anh | ✅ | CLAUDE.md |
| D-41 | 28/11/2026 | Bình luận lồng tối đa 3 cấp | ✅ | BR-CMT-06 |
| D-42 | 28/11/2026 | SĐT, ngày sinh, địa chỉ (tuỳ chọn) chỉ Super Admin xem được | ✅ | BR-PROF-09 |
| D-43 | 28/11/2026 | Repo giữ public. Thông tin giúp lách hệ thống chống spam (ngưỡng, danh sách từ khoá) không đưa lên repo | ✅ | CLAUDE.md |
| D-44 | 28/11/2026 | Triển khai phương án A: Vercel (Next.js + NestJS serverless) + Neon + Cloudflare R2 + Resend; việc theo lịch xử lý khi có request + cron GitHub Actions (**phần cron thay bởi D-81**) | ✅ | [deployment](../architecture/deployment.md) |
| D-45 | 28/11/2026 | Công cụ AI: Spec Kit v1.4.5 làm quy trình chính theo từng tính năng; giữ 5 skill Superpowers không trùng vai trò (TDD, systematic-debugging, verification-before-completion, receiving-code-review, finishing-a-development-branch); plugin unslop (heydamir). Cài ở phạm vi dự án | ✅ | CLAUDE.md |
| D-46 | 28/11/2026 | Ban hành hiến pháp dự án v1.0.0 (`.specify/memory/constitution.md`): 6 nguyên tắc, trong đó ẩn danh / quyền riêng tư và test trước là không thoả hiệp | ✅ | constitution |
| D-47 | 28/11/2026 | Ẩn / khôi phục bài không ghi đè trạng thái bình luận; hiển thị bình luận suy ra từ trạng thái bài lúc đọc | ✅ | post-lifecycle |
| D-48 | 28/11/2026 | Chuyển trạng thái bài / bình luận chạy trong transaction, khoá dòng bằng `SELECT ... FOR UPDATE`, kiểm tra lại trạng thái trước khi cập nhật; người đến sau nhận "Đã được xử lý" | ✅ | BR-MOD-02 |
| D-49 | 28/11/2026 | Người gửi bị khoá khi bài đang chờ: bài vẫn ở hàng chờ, Moderator tự quyết; hàng chờ hiện nhãn "Người gửi đang bị khoá" | ✅ | BR-MOD-03, Q-32 |
| D-50 | 28/11/2026 | Mã công khai `#N` cấp lúc bài được duyệt | ✅ | BR-POST-01 |
| D-51 | 28/11/2026 | Người gửi tự ẩn bài thì không tự hiện lại được, phải liên hệ Super Admin; người gửi xem được bài của mình bị ẩn kèm lý do | ✅ | BR-OWN-08, 09 |
| D-52 | 28/11/2026 | Bài bị từ chối có nút "Gửi lại" tạo bài mới điền sẵn nội dung | ✅ | BR-OWN-07 |
| D-53 | 28/11/2026 | Bài chờ duyệt không tự huỷ; hàng chờ xếp cũ nhất lên đầu (xem lại sau nếu cần). Giới hạn bài / ngày tính theo lần gửi, kể cả bài đã rút | ✅ | BR-MOD-01, BR-BLOCK-06 |
| D-54 | 28/11/2026 | Người viết tự ẩn (xoá mềm) được bình luận của mình | ✅ | BR-CMT-07 |
| D-55 | 28/11/2026 | Bình luận bị ẩn mà có trả lời: trả lời vẫn hiện, chỗ gốc ghi "Bình luận đã bị xoá" (tự ẩn) hoặc "Bình luận đã bị ẩn" (kiểm duyệt) | ✅ | BR-CMT-08 |
| D-56 | 28/11/2026 | Nhãn khoá trên hàng chờ chỉ ghi "Người gửi đang bị khoá", không kèm tên, áp dụng cả bài ẩn danh. Trong danh sách khoá Moderator xem được, lượt khoá tạo từ nội dung ẩn danh hiện "Tác giả của một nội dung ẩn danh" + liên kết tới nội dung, không hiện tên | ✅ | BR-MOD-03, BR-ANON-14 |
| D-57 | 28/11/2026 | Yêu cầu xem danh tính: được duyệt thì Moderator xem trong 7 ngày; Moderator tự huỷ được yêu cầu đang chờ; thấy tên hiển thị + email; ghi nhật ký mỗi lần mở xem; SA từ chối phải ghi lý do | ✅ | identity-request-lifecycle |
| D-58 | 28/11/2026 | Số liệu minh bạch hằng tháng = số yêu cầu được duyệt + số lần SA xem trực tiếp | ✅ | BR-ANON-10 |
| D-59 | 28/11/2026 | Chốt danh mục use case UC-01 → UC-31; thiết kế phải dễ mở rộng (xem extensibility.md) | ✅ | use-cases |
| D-60 | 28/11/2026 | Thông báo cho người dùng chỉ trong web; email chỉ dùng cho báo khẩn | ✅ | BR-NOTI-01 |
| D-61 | 28/11/2026 | 5 loại cảm xúc (thích, thương, haha, wow, buồn); mỗi người một cảm xúc mỗi bài, đổi được | ✅ | BR-REACT-01 |
| D-62 | 28/11/2026 | Duyệt 6 điểm mở rộng: danh mục lưu mã chữ (không enum DB); phân quyền RBAC theo quyền cụ thể + kiểm tra theo đối tượng; vòng đời là dữ liệu; sự kiện nghiệp vụ; kênh thông báo / lưu file qua interface; API `/api/v1` | ✅ | [extensibility](../architecture/extensibility.md) |
| D-63 | 28/11/2026 | Xoá tài khoản theo phương án C: người dùng bấm "Yêu cầu xoá tài khoản" trong trang hồ sơ, Super Admin xác nhận và thực hiện trong trang admin. Không chọn "không cho xoá" vì Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15 (hiệu lực 01/01/2026) cho quyền yêu cầu xoá | ✅ | [account-deletion](../sequences/account-deletion.md) |
| D-64 | 28/11/2026 | Sửa hiến pháp lên v1.0.1: xoá dữ liệu cá nhân khi xoá tài khoản là ngoại lệ của nguyên tắc III (nội dung vẫn chỉ ẩn, không xoá) | ✅ | constitution |
| D-65 | 28/11/2026 | Xoá tài khoản: đăng nhập lại tạo tài khoản mới hoàn toàn; có ô tuỳ chọn ẩn toàn bộ bài và bình luận (ẩn dạng `AUTHOR`); có vụ việc đang mở thì trang admin cảnh báo, SA tự quyết xoá ngay hay tạm hoãn (ghi lý do, báo người yêu cầu) | ✅ | BR-ACC-03..05 |
| D-66 | 28/11/2026 | ORM: Drizzle (có sẵn khoá dòng `FOR UPDATE`, sinh schema Zod từ bảng, nhẹ cho serverless) | ✅ | [database](../database/conventions.md) |
| D-67 | 28/11/2026 | Khoá chính UUID v7 cho mọi bảng; mã công khai `#N` của bài là cột riêng tăng dần | ✅ | [database](../database/conventions.md) |
| D-68 | 28/11/2026 | Nhật ký thao tác: một bảng chung, chỉ thêm, không sửa / xoá; ghi ai, làm gì, đối tượng, chi tiết JSON, thời điểm; không lưu IP | ✅ | [database](../database/conventions.md) |
| D-69 | 28/11/2026 | Tìm kiếm gõ không dấu được, dùng `unaccent` + `pg_trgm` của PostgreSQL (tìm theo trigram, không dùng full-text search) | ✅ | [database](../database/conventions.md) |
| D-70 | 28/11/2026 | Mặc định dữ liệu: `timestamptz` (UTC, hiển thị giờ VN); số cảm xúc / bình luận đếm lúc đọc; cấu hình trong bảng + schema Zod, ngưỡng ban đầu từ biến môi trường; thông báo giữ 90 ngày; migration của Drizzle commit vào repo | ✅ | [database](../database/conventions.md) |
| D-71 | 29/11/2026 | Tác giả bài / bình luận ẩn danh: cột `author_id` trong bảng nội dung + 3 lớp chặn (schema Zod cho response, một hàm hiển thị tác giả duy nhất, test tự động kiểm tra mọi API công khai) | ✅ | [database](../database/conventions.md) |
| D-72 | 29/11/2026 | Giới hạn số bài tính theo 24 giờ trượt (không theo ngày lịch); thông báo cho biết thời điểm gửi tiếp được | ✅ | BR-BLOCK-06 |
| D-73 | 29/11/2026 | Kết nối database: `pg` Pool nhỏ + chuỗi kết nối pooled của Neon; kiểm tra lại tài liệu Neon / Vercel ở bước 4 | ✅ | [database](../database/conventions.md) |
| D-74 | 29/11/2026 | Lý do báo cáo: spam; quấy rối / bắt nạt; nội dung người lớn / bạo lực; lộ thông tin cá nhân người khác; khác (bắt buộc mô tả). Báo cáo bài chỉ vào hàng chờ, không tự ẩn | ✅ | BR-REP |
| D-75 | 29/11/2026 | Mã `#N` cấp bằng bảng `counters` có khoá dòng, không dùng sequence (tránh nhảy số) | ✅ | [erd](../database/erd.md) |
| D-76 | 29/11/2026 | Người dùng huỷ được yêu cầu xoá tài khoản đang chờ | ✅ | BR-ACC-06 |
| D-77 | 29/11/2026 | Mỗi bài thuộc tối đa một chủ đề (có thể để trống) | ✅ | BR-POST-02 |
| D-78 | 29/11/2026 | Thả cảm xúc trên cả bài và bình luận, cùng 5 loại, mỗi người một cảm xúc trên mỗi bài / bình luận. Lưu thành hai bảng `post_reactions`, `comment_reactions` để giữ khoá ngoại | ✅ | BR-REACT |
| D-79 | 29/11/2026 | Phiên đăng nhập: cookie chứa **mã phiên ngẫu nhiên** (không phải JWT access token), `HttpOnly`/`Secure`/`SameSite=Lax`; DB lưu bản băm; 30 ngày trượt; role đọc lại mỗi request; chống CSRF bằng kiểm tra `Origin` | ✅ | [system-overview](../architecture/system-overview.md) |
| D-80 | 29/11/2026 | Email khẩn gửi bằng địa chỉ gửi thử của Resend tới chính email của SA, không cần tên miền; kiểm tra lại lúc code | ✅ | [system-overview](../architecture/system-overview.md) |
| D-81 | 29/11/2026 | Cron dùng **cron-job.org** thay cho GitHub Actions (repo public không có commit 60 ngày thì GitHub tắt lịch; lịch GitHub hay trễ). 4 việc: nhắc yêu cầu khẩn (15 phút), dọn thông báo, dọn phiên hết hạn, dọn ảnh không gắn bài (hằng ngày) | ✅ | [system-overview](../architecture/system-overview.md) |
| D-82 | 29/11/2026 | Tải ảnh theo phương án A: trình duyệt thu nhỏ + chuyển webp (~85%), mỗi ảnh một request; server xử lý lại bằng sharp (xoay theo EXIF rồi xoá metadata, sRGB, webp ~90%). Giới hạn **tối đa ~4 megapixel** thay cho cạnh dài 1920px (giữ nét ảnh chụp màn hình dài); ảnh gốc chọn từ máy **≤ 15MB** | ✅ | [system-overview](../architecture/system-overview.md), BR-MEDIA |
| D-83 | 29/11/2026 | Phân trang: cursor cho danh sách thay đổi liên tục (kho bài, bình luận, thông báo, hàng chờ); số trang cho bảng quản trị | ✅ | [api](../api/README.md) |
| D-84 | 29/11/2026 | Mỗi chuyển trạng thái là một endpoint hành động riêng (`POST .../approve`, `/reject`, `/hide`), không dùng `PATCH { status }` | ✅ | [api](../api/README.md) |
| D-85 | 29/11/2026 | Endpoint quản trị nằm dưới `/admin/*`, schema response tách riêng khỏi API công khai | ✅ | [api](../api/README.md) |
| D-86 | 29/11/2026 | Đường dẫn bài: công khai dùng mã `#N`, tác giả / quản trị dùng UUID | ✅ | [api](../api/README.md) |
| D-87 | 29/11/2026 | Cấu trúc response: thành công `{ data, meta }`, lỗi `{ error: { code, message, fields, details } }`; không có trường `success` | ✅ | [api](../api/README.md) |
| D-88 | 29/11/2026 | Xử lý lỗi tập trung ở cả hai phía: danh mục mã lỗi (mã, HTTP, câu tiếng Việt mặc định) trong `shared`; bộ lọc lỗi toàn cục NestJS; frontend gọi API qua một hàm duy nhất; lỗi không lường trước không lộ chi tiết; log không chứa nội dung, danh tính, email | ✅ | [api](../api/README.md) |
| D-89 | 29/11/2026 | Thêm 6 endpoint sau rà soát: `POST /me/avatar`, `GET /me/private-profile`, `GET /admin/comments/{id}`, `GET /admin/users/{id}`, `GET /admin/summary`, `GET /health` | ✅ | [endpoints](../api/endpoints.md) |
| D-90 | 29/11/2026 | Giới hạn số báo cáo mỗi người theo giờ, giá trị do SA cấu hình, không ghi trong repo | ✅ | BR-REP-04 |
| D-91 | 29/11/2026 | Có danh sách "ai đã thả cảm xúc" trên bài và bình luận (như Facebook) | ✅ | BR-REACT-03 |
| D-92 | 29/11/2026 | Danh sách người thả cảm xúc chỉ người đã đăng nhập xem được | ✅ | BR-REACT-03 |
| D-93 | 29/11/2026 | Tác giả ẩn danh thả cảm xúc vào chính nội dung ẩn danh của mình (bài hoặc bình luận): vẫn đếm, trong danh sách hiện "Ẩn danh" thay vì tên, như Facebook | ✅ | BR-REACT-04 |
| D-94 | 29/11/2026 | Độ dài: bài 10–5000 ký tự, bình luận 1–1000 ký tự | ✅ | BR-POST-03, BR-CMT-09 |
| D-95 | 29/11/2026 | Người gửi tự chọn chủ đề (không bắt buộc); Moderator đổi được khi duyệt | ✅ | BR-POST-04 |
| D-96 | 29/11/2026 | Bộ lọc từ khoá áp dụng cả bài viết: từ cấm chặn ngay lúc gửi; từ nghi vấn vẫn vào hàng chờ và được tô sáng cho Moderator | ✅ | BR-POST-05 |
| D-97 | 29/11/2026 | Giới hạn số ảnh tải lên chưa gắn bài của mỗi người, SA cấu hình | ✅ | BR-MEDIA-07 |
| D-98 | 29/11/2026 | Lý do từ chối / ẩn dùng chung một danh sách: Spam; Quấy rối / bắt nạt; Người lớn / bạo lực; Lộ thông tin cá nhân hoặc nêu tên thật người khác; Không phù hợp nội quy; Trùng lặp; Khác (bắt buộc ghi chú) | ✅ | BR-MOD-04 |
| D-99 | 29/11/2026 | Quy tắc không tự duyệt áp dụng cả bình luận: không tự duyệt bình luận chờ của mình, không tự giữ lại bình luận của mình bị báo cáo | ✅ | BR-OWN-05 |
| D-100 | 29/11/2026 | Nhãn "Tác giả" trên bình luận của người viết bài; **không** gắn khi bài ẩn danh mà bình luận công khai (tránh lộ danh tính) | ✅ | BR-CMT-10 |
| D-101 | 29/11/2026 | Thông báo kiểu Facebook: báo bình luận mới vào bài mình, trả lời bình luận mình, cảm xúc vào bài / bình luận mình, người khác bình luận vào bài mình đã bình luận, kết quả kiểm duyệt; **gộp** sự kiện cùng loại trên cùng nội dung; tắt thông báo theo bài; người ẩn danh luôn hiện "Ẩn danh"; trình duyệt hỏi số chưa đọc ~30–60 giây (không đẩy tức thì, không push notification trong MVP) | ✅ | BR-NOTI-02..06 |
| D-102 | 29/11/2026 | Tên đặt lần đầu ở form hồ sơ không tính vào giới hạn đổi tên 30 ngày | ✅ | BR-PROF-05 |
| D-103 | 29/11/2026 | Bị yêu cầu đổi tên thì được đổi ngay, bỏ qua giới hạn 30 ngày; đổi xong thì xoá cờ yêu cầu | ✅ | BR-PROF-06 |
| D-104 | 29/11/2026 | Moderator không thấy người báo cáo (chỉ số lượng, lý do, ghi chú); SA thấy để điều tra lạm dụng | ✅ | BR-REP-05 |
| D-105 | 29/11/2026 | Moderator chỉ khoá được User; SA khoá được User và Moderator; không ai khoá được SA | ✅ | BR-BLOCK-07 |
| D-106 | 29/11/2026 | Moderator xem số liệu về nội dung và kiểm duyệt; số liệu người dùng, yêu cầu xem danh tính, lượt khoá, hiệu suất từng Moderator chỉ SA xem | ✅ | [admin](../api/admin.md) |
