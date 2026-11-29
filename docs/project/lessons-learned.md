# Bài học: các lỗi hay gặp và cách tránh

> Ghi lại từ các lỗi đã phát hiện khi phân tích và thiết kế. **Đọc trước khi** viết quy tắc nghiệp vụ, ERD, đặc tả API hoặc spec tính năng.
> Khi phát hiện lỗi mới có khả năng lặp lại: thêm một mục vào đây (mã `L-xx`), ghi lỗi gốc đã gặp.

## Checklist nhanh

Trước khi chốt một quy tắc, bảng, endpoint hay spec, tự hỏi:

- [ ] **Lộ danh tính gián tiếp?** Thông tin này hiện cạnh nội dung ẩn danh có giúp đoán ra người viết không? (L-01)
- [ ] **Mâu thuẫn quy tắc?** Có quy tắc nào khác cùng tác động lên hành động này, nhất là một quy tắc "bắt buộc làm" đi cùng một quy tắc "giới hạn"? (L-02)
- [ ] **Tự động bị lạm dụng?** Cơ chế tự động do người dùng kích hoạt đã có giới hạn tần suất chưa? (L-03)
- [ ] **Thứ tự tạo dữ liệu?** Bản ghi con có thể tồn tại **trước** bản ghi cha không? (L-04)
- [ ] **Giới hạn hạ tầng?** Con số vừa chốt có vượt giới hạn của Vercel / Neon / R2 / Resend không? (L-05)
- [ ] **Theo thời gian?** Quy tắc có phụ thuộc thời gian trôi qua không? Backend serverless không có bộ hẹn giờ. (L-06)
- [ ] **Hai người cùng lúc?** Hai request đồng thời có làm sai kết quả không? (L-07)
- [ ] **Repo public?** Có đang ghi ngưỡng, từ khoá hay bí mật vào file sẽ commit không? (L-08)
- [ ] **Tài liệu lệch nhau?** Đã tìm mọi chỗ nhắc tới quyết định / câu hỏi vừa thay đổi chưa? (L-09)

---

## L-01. Lộ danh tính gián tiếp

Đây là lỗi **gặp nhiều nhất**. Không trả tên người viết là chưa đủ: một chi tiết đi kèm cũng có thể giúp người xem đoán ra.

| Lần gặp | Chỗ lộ | Cách đã chặn |
|---|---|---|
| D-56 | Nhãn "Người gửi đang bị khoá" kèm tên trên bài ẩn danh; Moderator vừa khoá ai đó là đoán ra | Nhãn không kèm tên; danh sách khoá ghi "Tác giả của một nội dung ẩn danh" |
| D-93 | Tác giả ẩn danh thả cảm xúc vào bài của mình, tên hiện trong danh sách | Hiện "Ẩn danh" |
| D-100 | Bài ẩn danh, tác giả bình luận công khai, gắn nhãn "Tác giả" | Không gắn nhãn trong trường hợp này |
| BR-NOTI-04 | Câu gộp thông báo "Minh, Lan và 3 người khác" | Người ẩn danh luôn là "Ẩn danh" khi gộp |
| D-71 | API vô tình trả `author_id` khi lấy thừa cột | Schema Zod cho response + một hàm hiển thị tác giả + test tự động |
| D-20 | Toạ độ GPS trong EXIF của ảnh | Xoá metadata ở server |
| D-88 | Log lỗi chứa nội dung / email | Log không ghi dữ liệu nhạy cảm |

**Cách tránh**: mọi chỗ hiển thị con người (tác giả, người thả cảm xúc, người trong thông báo, người bị khoá) đều đi qua **hàm hiển thị tác giả chung**, và luôn tự hỏi câu đầu của checklist.

## L-02. Hai quy tắc cùng tác động một hành động, mâu thuẫn nhau

| Lần gặp | Mâu thuẫn | Cách sửa |
|---|---|---|
| D-103 | BR-PROF-06 bắt đổi tên mới dùng tiếp; BR-PROF-05 không cho đổi tên trong 30 ngày → người dùng bị kẹt | Bị yêu cầu thì được đổi ngay |
| D-102 | Giới hạn 30 ngày tính cả tên đặt lần đầu → gõ nhầm lúc đăng ký không sửa được | Tên đặt lần đầu không tính |

**Cách tránh**: khi thêm một **giới hạn**, tìm trong `business-rules.md` mọi quy tắc **bắt buộc** cùng hành động đó (và ngược lại).

## L-03. Cơ chế tự động có thể bị lạm dụng

| Lần gặp | Lỗ hổng | Cách sửa |
|---|---|---|
| D-90 | Đủ M người báo cáo là bình luận tự ẩn, nhưng không giới hạn số báo cáo → một nhóm dùng báo cáo để ẩn bình luận người họ ghét | Giới hạn số báo cáo / giờ |
| D-53 | Giới hạn số bài / ngày không tính bài đã rút → gửi rồi rút liên tục để spam hàng chờ | Tính theo lần gửi |
| D-97 | Tải ảnh không cần gắn bài → lấp đầy R2 | Giới hạn ảnh chưa gắn bài |
| D-72 | Giới hạn theo ngày lịch → gửi gấp đôi quanh nửa đêm | 24 giờ trượt |

**Cách tránh**: mọi hành động người dùng có thể lặp lại (gửi, báo cáo, tải lên) đều cần giới hạn tần suất, và giới hạn phải tính cả những lần "rút lại".

## L-04. Bản ghi con được tạo trước bản ghi cha

| Lần gặp | Lỗi | Cách sửa |
|---|---|---|
| ERD `post_images` | Ảnh tải lên **trước** khi có bài, nhưng `post_id` bắt buộc | `post_id` cho phép trống, thêm `uploader_id`; cron dọn ảnh mồ côi |

**Cách tránh**: với mỗi khoá ngoại, đi lại luồng giao diện thật và hỏi: ở bước đó bản ghi cha đã tồn tại chưa?

## L-05. Con số nghiệp vụ vượt giới hạn hạ tầng

| Lần gặp | Lỗi | Cách sửa |
|---|---|---|
| D-82 | Ảnh 5MB (D-31) nhưng Vercel Function chỉ nhận ≤ 4,5MB | Trình duyệt thu nhỏ trước, server xử lý lại |
| D-73 | Pooler Neon chạy chế độ transaction, không dùng được `SET` cấp phiên, advisory lock cấp phiên | Mọi bước của transaction trên **một** client |

**Cách tránh**: khi chốt con số (dung lượng, thời gian, số kết nối), tra giới hạn của nhà cung cấp **cùng lúc**. Ghi số liệu kèm ngày tra trong `architecture/`.

## L-06. Quy tắc theo thời gian trên backend serverless

Backend chỉ chạy khi có request, không có bộ hẹn giờ.

| Kiểu quy tắc | Cách làm |
|---|---|
| Hết hạn (yêu cầu 72 giờ, quyền xem 7 ngày, khoá) | **Tính lúc đọc** |
| Phải chủ động làm khi không ai vào web (email nhắc khẩn) | Cron bên ngoài (D-81) |

**Cách tránh**: với mỗi quy tắc có chữ "sau X giờ", hỏi: nếu không ai vào web thì việc này có cần xảy ra không?

## L-07. Hai request cùng lúc

| Lần gặp | Lỗi | Cách sửa |
|---|---|---|
| D-48 | Hai Moderator cùng duyệt một bài | Transaction + `SELECT … FOR UPDATE`, kiểm tra lại trạng thái |
| posts.md | Bấm "Gửi" hai lần cùng lúc lọt quá giới hạn số bài | Khoá dòng người dùng trước khi đếm |
| D-75 | Sequence PostgreSQL nhảy số khi transaction lỗi | Bảng `counters` có khoá dòng |

**Cách tránh**: mọi thao tác "đọc → kiểm tra → ghi" đều chạy trong transaction có khoá dòng.

## L-08. Repo public

| Lần gặp | Lỗi | Cách sửa |
|---|---|---|
| D-43 | Ngưỡng chống spam ghi trong tài liệu công khai | Chuyển sang `docs/_private/` (gitignore); khi code đọc từ cấu hình |
| posts.md | Lỗi `BANNED_KEYWORD` định trả lại từ bị cấm → thử vài lần là dò ra danh sách | Không trả lại từ bị cấm |

**Cách tránh**: trước khi commit, tìm các con số ngưỡng và từ khoá trong phần thay đổi.

## L-09. Tài liệu lệch nhau sau khi đổi quyết định

| Lần gặp | Lỗi |
|---|---|
| CLAUDE.md | Vẫn ghi "Triển khai còn mở (Q-20, Q-21)" sau khi đã chốt D-38, D-44 |
| endpoints.md | Ghi tổng 75 endpoint, đếm lại thực tế là 71 (một dòng chứa 3 endpoint) |

**Cách tránh**:
- Khi chốt / đổi quyết định, **tìm mã cũ** (`Q-xx`, `D-xx`) trong toàn bộ `docs/` và `CLAUDE.md`, sửa hết.
- Con số tổng hợp (số endpoint, số bảng, số quyết định) phải **đếm bằng lệnh**, không cộng nhẩm.

## L-10. Cấu hình môi trường Windows

| Lần gặp | Lỗi | Cách sửa |
|---|---|---|
| Commit bước 5 | Git trên Windows (`core.autocrlf=true`) đổi LF thành CRLF, sinh thay đổi giả | `.gitattributes` với `* text=auto eol=lf` |
