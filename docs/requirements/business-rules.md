# Quy tắc nghiệp vụ

Ký hiệu: ✅ Đã chốt · ⏳ Đề xuất, chờ chốt · 🔜 Để sau

---

## BR-ANON — Ẩn danh và xem danh tính

| Mã | Quy tắc | |
|---|---|---|
| BR-ANON-01 | Người gửi chọn công khai hoặc ẩn danh cho từng bài và từng bình luận | ✅ D-03 |
| BR-ANON-02 | Bài / bình luận ẩn danh: người xem và Moderator đều chỉ thấy "Ẩn danh" | ✅ D-04 |
| BR-ANON-03 | Moderator muốn biết người gửi: menu ⋯ → "Yêu cầu xem người gửi" → chọn lý do và mô tả → gửi Super Admin | ✅ D-04 |
| BR-ANON-04 | Super Admin duyệt hoặc từ chối yêu cầu, kèm ghi chú. Super Admin cũng xem trực tiếp được | ✅ D-04 |
| BR-ANON-05 | Danh mục lý do: đe doạ / bạo lực, nguy cơ tự hại, bắt nạt / bôi nhọ, spam, khác (bắt buộc mô tả) | ✅ D-14 |
| BR-ANON-06 | Khi được duyệt, chỉ Moderator đã yêu cầu thấy người gửi, và chỉ của đúng bài / bình luận đó | ✅ D-14 |
| BR-ANON-07 | Mọi lần gửi yêu cầu, duyệt, từ chối và mọi lần Super Admin xem trực tiếp đều ghi nhật ký | ✅ D-14 |
| BR-ANON-08 | Các thao tác thường ngày **không cần** lộ danh tính: ẩn bài, khoá tạm "tác giả của bài này". Hệ thống tự áp lên đúng tài khoản | ✅ D-14 |
| BR-ANON-09 | Yêu cầu có lý do "nguy cơ tự hại" hoặc "đe doạ / bạo lực" là **khẩn**: gửi email ngay cho Super Admin | ✅ D-14, D-30 |
| BR-ANON-10 | **Không** báo cho người gửi khi danh tính bị xem. Trang Quy định ghi rõ chính sách và công khai số lần xem danh tính mỗi tháng | ✅ D-30, D-58 |
| BR-ANON-11 | Yêu cầu không được xử lý sau **72 giờ** thì tự huỷ, Moderator gửi lại được | ✅ D-30 |
| BR-ANON-12 | Yêu cầu khẩn chưa xử lý sau **1 giờ** thì gửi email nhắc lại | ✅ D-30 |
| BR-ANON-13 | Kênh báo khẩn trong MVP là email. Telegram bot để sau | ✅ D-30 / 🔜 |
| BR-ANON-14 | Lượt khoá tạo từ nội dung ẩn danh: Moderator chỉ thấy "Tác giả của một nội dung ẩn danh" + liên kết tới nội dung, không thấy tên | ✅ D-56 |
| BR-ANON-15 | Yêu cầu được duyệt cho Moderator xem danh tính trong **7 ngày**, chỉ gồm tên hiển thị + email. Hết hạn phải gửi yêu cầu mới | ✅ D-57 |
| BR-ANON-16 | Moderator tự huỷ được yêu cầu đang chờ. SA từ chối phải ghi lý do. Mỗi lần mở xem danh tính đều ghi nhật ký | ✅ D-57 |

---

## BR-HIDE — Ẩn nội dung (xoá mềm)

| Mã | Quy tắc | |
|---|---|---|
| BR-HIDE-01 | Moderator và Super Admin chỉ được ẩn, không xoá vĩnh viễn | ✅ D-05 |
| BR-HIDE-02 | Trước khi ẩn phải gõ lại một chuỗi để xác nhận | ✅ D-06 |
| BR-HIDE-03 | Chuỗi xác nhận: **bài** gõ mã bài (ví dụ `#1234`); **bình luận** gõ `XÁC NHẬN` | ✅ D-35 |
| BR-HIDE-04 | Ẩn bắt buộc chọn lý do theo danh mục. Người gửi nhận thông báo kèm lý do | ✅ D-35 |
| BR-HIDE-05 | Chỉ Super Admin khôi phục được nội dung đã ẩn | ✅ |
| BR-HIDE-06 | Ẩn bài thì toàn bộ bình luận của bài cũng ẩn theo; khôi phục bài thì bình luận hiện lại | ✅ D-35 |

---

## BR-BLOCK — Khoá tài khoản

| Mã | Quy tắc | |
|---|---|---|
| BR-BLOCK-01 | Moderator khoá tạm tối đa 24h. Super Admin khoá dài hạn, vĩnh viễn và gỡ khoá | ✅ D-07 |
| BR-BLOCK-02 | Khoá là **chặn tương tác**: không gửi bài, bình luận, thả cảm xúc, báo cáo. Vẫn đăng nhập và đọc được | ✅ D-17 |
| BR-BLOCK-03 | Mốc thời gian: Moderator 1h / 24h. Super Admin 3 / 7 / 30 ngày / vĩnh viễn | ✅ D-17 |
| BR-BLOCK-04 | Khoá bắt buộc ghi lý do. Người bị khoá thấy thanh thông báo gồm lý do và thời điểm hết khoá | ✅ D-17 |
| BR-BLOCK-05 | Giới hạn tự động số bài mỗi ngày và số bình luận mỗi phút. Giá trị do Super Admin cấu hình, không ghi trong tài liệu công khai | ✅ D-17, D-36 |
| BR-BLOCK-06 | Giới hạn số bài tính theo **lần gửi** (kể cả bài đã rút) trong **24 giờ trượt**; bị chặn thì báo thời điểm gửi tiếp được | ✅ D-53, D-72 |
| BR-BLOCK-07 | Moderator chỉ khoá được User; SA khoá được User và Moderator; không ai khoá được SA | ✅ D-105 |

Lý do không chặn đăng nhập: tạo tài khoản Google mới rất dễ nên chặn đăng nhập không giúp gì thêm. Ngược lại, người bị khoá cần đăng nhập được để đọc lý do và thời hạn.

---

## BR-EDIT — Quản trị viên chỉnh sửa bài (🔜 để sau)

MVP **không có** chỉnh sửa bài của người khác (D-15). Bài cần sửa thì **từ chối kèm lý do** để người gửi tự viết lại.

Bản phác thảo nếu sau này làm, giữ lại để tham khảo:
- Chỉ sửa khi bài còn trong hàng chờ; bài đã đăng chỉ có thể ẩn.
- Chỉ che tên người thật, xoá thông tin cá nhân, sửa chính tả; không đổi ý nội dung.
- Lưu bản gốc và bản đã sửa; bài đăng lên có nhãn "Đã được quản trị viên chỉnh sửa".
- Người gửi xem hai bản đặt cạnh nhau; không đồng ý thì tự ẩn bài.

---

## BR-CMT — Bình luận (mô hình lai)

| Mã | Quy tắc | |
|---|---|---|
| BR-CMT-01 | Mặc định bình luận hiện ngay, không cần duyệt | ✅ D-16 |
| BR-CMT-02 | Từ khoá chia hai mức, Super Admin cấu hình: **cấm** (chặn gửi, báo người dùng sửa lại) và **nghi vấn** (vẫn nhận nhưng đưa vào hàng chờ, chưa hiện) | ✅ D-16 |
| BR-CMT-03 | Bình luận của tài khoản mới (dưới N ngày) hoặc từng bị khoá thì vào hàng chờ | ✅ D-16, D-36 |
| BR-CMT-04 | Bình luận bị M người khác nhau báo cáo thì tự ẩn tạm, chờ Moderator xem | ✅ D-16, D-36 |
| BR-CMT-05 | Bình luận có tuỳ chọn ẩn danh như bài viết | ✅ D-03 |
| BR-CMT-06 | Trả lời lồng **tối đa 3 cấp**. Trả lời sâu hơn thì xếp ở cấp 3, kèm @tên người được trả lời | ✅ D-33, D-41 |
| BR-CMT-07 | Người viết tự ẩn (xoá mềm) được bình luận của mình | ✅ D-54 |
| BR-CMT-08 | Bình luận bị ẩn mà có trả lời: trả lời vẫn hiện; chỗ gốc ghi \"Bình luận đã bị xoá\" (tự ẩn) hoặc \"Bình luận đã bị ẩn\" (kiểm duyệt) | ✅ D-55 |
| BR-CMT-09 | Nội dung bình luận 1–1000 ký tự | ✅ D-94 |
| BR-CMT-10 | Bình luận của người viết bài có nhãn "Tác giả", **trừ khi** bài ẩn danh mà bình luận công khai | ✅ D-100 |

> Giá trị N, M và các giới hạn tự động: Super Admin cấu hình trong hệ thống, không ghi trong tài liệu công khai (repo public).

---

## BR-OWN — Quyền của người gửi với bài của mình

| Mã | Quy tắc | |
|---|---|---|
| BR-OWN-01 | Trang "Bài của tôi" dành cho **mọi người đã gửi bài**, không phân biệt role | ✅ D-18 |
| BR-OWN-02 | Rút bài khi đang chờ duyệt | ✅ D-08 |
| BR-OWN-03 | Ẩn (xoá mềm) bài đã đăng của mình | ✅ D-08 |
| BR-OWN-04 | Nhận thông báo khi bài được duyệt / bị từ chối / bị ẩn, kèm lý do | ✅ D-08 |
| BR-OWN-05 | Không ai tự duyệt bài của mình. Bài của Moderator do Moderator khác hoặc Super Admin duyệt. Bài của Super Admin do Moderator duyệt Áp dụng cả bình luận: không tự duyệt bình luận chờ của mình, không tự giữ lại bình luận của mình bị báo cáo | ✅ D-18, D-99 |
| BR-OWN-06 | **Không** sửa được bài, kể cả khi đang chờ duyệt. Muốn sửa thì rút bài rồi gửi lại | ✅ D-35 |
| BR-OWN-07 | Bài bị từ chối có nút \"Gửi lại\": tạo bài mới điền sẵn nội dung cũ, bài cũ giữ trạng thái bị từ chối | ✅ D-52 |
| BR-OWN-08 | Bài người gửi tự ẩn thì không tự hiện lại được, phải liên hệ Super Admin | ✅ D-51 |
| BR-OWN-09 | Người gửi xem được bài của mình bị Moderator / SA ẩn, kèm lý do | ✅ D-51 |

---

## BR-POST — Bài viết

| Mã | Quy tắc | |
|---|---|---|
| BR-POST-01 | Mã công khai `#N` cấp lúc bài được duyệt, để dãy số liền mạch | ✅ D-50, D-75 |
| BR-POST-02 | Mỗi bài thuộc tối đa một chủ đề, có thể để trống | ✅ D-77 |
| BR-POST-03 | Nội dung bài 10–5000 ký tự | ✅ D-94 |
| BR-POST-04 | Người gửi tự chọn chủ đề (không bắt buộc); Moderator đổi được khi duyệt | ✅ D-95 |
| BR-POST-05 | Bài chứa **từ cấm** bị chặn ngay lúc gửi. Bài chứa **từ nghi vấn** vẫn vào hàng chờ, các từ đó được tô sáng cho Moderator | ✅ D-96 |

Vòng đời đầy đủ: [post-lifecycle.md](../sequences/post-lifecycle.md), [comment-lifecycle.md](../sequences/comment-lifecycle.md).

---

## BR-MOD — Hàng chờ kiểm duyệt

| Mã | Quy tắc | |
|---|---|---|
| BR-MOD-01 | Bài chờ duyệt không tự huỷ. Hàng chờ xếp bài cũ nhất lên đầu và hiện thời gian đã chờ | ✅ D-53 |
| BR-MOD-02 | Hai người cùng xử lý một bài / bình luận: khoá dòng (`SELECT ... FOR UPDATE`) trong transaction, kiểm tra lại trạng thái; người đến sau nhận "Đã được xử lý" | ✅ D-48 |
| BR-MOD-03 | Bài của người đang bị khoá vẫn ở hàng chờ, có nhãn "Người gửi đang bị khoá" | ✅ D-49, D-56 |
| BR-MOD-04 | Lý do từ chối / ẩn (dùng chung): Spam; Quấy rối / bắt nạt; Người lớn / bạo lực; Lộ thông tin cá nhân hoặc nêu tên thật người khác; Không phù hợp nội quy; Trùng lặp; Khác (bắt buộc ghi chú) | ✅ D-98 |

---

## BR-REP — Báo cáo vi phạm

| Mã | Quy tắc | |
|---|---|---|
| BR-REP-01 | Lý do: spam; quấy rối / bắt nạt; nội dung người lớn / bạo lực; lộ thông tin cá nhân người khác; khác (bắt buộc mô tả) | ✅ D-74 |
| BR-REP-02 | Mỗi người chỉ báo cáo một nội dung một lần | ✅ D-74 |
| BR-REP-03 | Báo cáo **bài** chỉ đưa vào hàng chờ của Moderator, không tự ẩn. Tự ẩn chỉ áp dụng cho bình luận (BR-CMT-04) | ✅ D-74 |
| BR-REP-04 | Giới hạn số báo cáo mỗi người theo giờ; giá trị do SA cấu hình, không ghi trong repo | ✅ D-90 |
| BR-REP-05 | Moderator không thấy ai đã báo cáo, chỉ thấy số lượng, lý do, ghi chú. SA thấy người báo cáo | ✅ D-104 |

---

## BR-NOTI — Thông báo

| Mã | Quy tắc | |
|---|---|---|
| BR-NOTI-01 | Thông báo cho người dùng chỉ hiện trong web. Email chỉ dùng để báo khẩn cho Super Admin | ✅ D-60 |
| BR-NOTI-02 | Sự kiện có thông báo: bình luận mới vào bài của mình; trả lời bình luận của mình; cảm xúc vào bài / bình luận của mình; người khác bình luận vào bài mình đã từng bình luận; kết quả kiểm duyệt (BR-OWN-04). Không tự báo hành động của chính mình | ✅ D-101 |
| BR-NOTI-03 | Gộp: sự kiện cùng loại trên cùng nội dung thành **một** thông báo ("Minh, Lan và 10 người khác…"); có sự kiện mới thì cập nhật, chuyển lại chưa đọc, đẩy lên đầu | ✅ D-101 |
| BR-NOTI-04 | Người thực hiện ẩn danh luôn hiện "Ẩn danh", kể cả khi gộp tên; tác giả ẩn danh thả cảm xúc vào chính nội dung của mình cũng hiện "Ẩn danh" | ✅ D-101, D-93 |
| BR-NOTI-05 | Người dùng tắt được thông báo của từng bài | ✅ D-101 |
| BR-NOTI-06 | Không đẩy tức thì: trình duyệt hỏi số chưa đọc khoảng 30–60 giây một lần và khi quay lại tab. Không có push notification trong MVP | ✅ D-101 |

---

## BR-REACT — Cảm xúc

| Mã | Quy tắc | |
|---|---|---|
| BR-REACT-01 | 5 loại: thích, thương, haha, wow, buồn. Mỗi người một cảm xúc trên mỗi bài, đổi hoặc bỏ được | ✅ D-61 |
| BR-REACT-02 | Thả cảm xúc được cả trên bình luận, cùng 5 loại, mỗi người một cảm xúc trên mỗi bình luận | ✅ D-78 |
| BR-REACT-03 | Có danh sách người đã thả cảm xúc, lọc được theo loại; **chỉ người đã đăng nhập** xem được | ✅ D-91, D-92 |
| BR-REACT-04 | Tác giả của một nội dung ẩn danh thả cảm xúc vào **chính nội dung đó**: vẫn đếm, trong danh sách hiện "Ẩn danh" thay vì tên. Áp dụng cho cả bài và bình luận | ✅ D-93 |

---

## BR-PROF — Hồ sơ và dữ liệu cá nhân

| Mã | Quy tắc | |
|---|---|---|
| BR-PROF-01 | Sau lần đầu đăng nhập, bắt buộc qua form hồ sơ trước khi dùng các tính năng khác | ✅ D-09 |
| BR-PROF-02 | Tên hiển thị: bắt buộc, 2–30 ký tự, không chứa từ cấm, **không cần duy nhất** | ✅ D-32 |
| BR-PROF-03 | Ảnh đại diện: dùng ảnh Google, tải ảnh lên hoặc ảnh mặc định | ✅ D-32 |
| BR-PROF-04 | Chưa cho tự khai lớp (vì chưa xác thực được). Tag lớp chỉ có sau khi xác thực lớp | ✅ D-32 / 🔜 D-12 |
| BR-PROF-05 | Đổi tên hiển thị tối đa 1 lần / 30 ngày. Tên đặt lần đầu ở form hồ sơ không tính | ✅ D-32, D-102 |
| BR-PROF-06 | Moderator bấm "Yêu cầu đổi tên" với tên mạo danh / phản cảm. Người dùng phải đổi tên ở lần vào tiếp theo mới dùng tiếp được. Khi bị yêu cầu thì được đổi ngay, bỏ qua giới hạn 30 ngày | ✅ D-32, D-103 |
| BR-PROF-07 | Bắt buộc tích "Đồng ý nội quy" ở form hồ sơ | ✅ D-32 |
| BR-PROF-08 | Bắt buộc chỉ có: email (từ Google), tên hiển thị, ảnh đại diện. Số điện thoại, ngày sinh, địa chỉ là **tuỳ chọn**, không bắt buộc | ✅ D-39 |
| BR-PROF-09 | SĐT, ngày sinh, địa chỉ **chỉ Super Admin xem được**. Không hiển thị công khai, Moderator không thấy, không trả về trong API công khai | ✅ D-42 |
| BR-PROF-10 | Form ghi rõ các trường này không bắt buộc và chỉ quản trị viên cấp cao xem được | ✅ D-42 |

---

## BR-ACC — Tài khoản

| Mã | Quy tắc | |
|---|---|---|
| BR-ACC-01 | Người dùng bấm "Yêu cầu xoá tài khoản" trong trang hồ sơ; Super Admin xác nhận (gõ email tài khoản) và thực hiện trong trang admin. Dữ liệu cá nhân bị xoá thật; nội dung đã đăng giữ lại với tác giả "Tài khoản đã xoá" | ✅ D-34, D-63 |
| BR-ACC-03 | Sau khi xoá, đăng nhập lại bằng cùng tài khoản Google tạo ra tài khoản mới hoàn toàn, không liên kết với tài khoản cũ | ✅ D-65 |
| BR-ACC-04 | Khi gửi yêu cầu xoá, người dùng chọn được "Ẩn luôn toàn bộ bài và bình luận của tôi" (ẩn dạng `AUTHOR`). Không chọn thì nội dung giữ nguyên, tác giả hiện "Tài khoản đã xoá" | ✅ D-65 |
| BR-ACC-05 | Tài khoản có vụ việc đang mở (yêu cầu xem danh tính đang chờ, đang bị khoá, báo cáo chưa xử lý): trang admin cảnh báo; SA chọn xoá ngay hoặc tạm hoãn. Tạm hoãn phải ghi lý do và thông báo cho người yêu cầu | ✅ D-65 |
| BR-ACC-06 | Người dùng huỷ được yêu cầu xoá tài khoản khi còn đang chờ | ✅ D-76 |
| BR-ACC-02 | Sau này: người dùng tự xoá tài khoản, nội dung đã đăng giữ lại nhưng hiện "Tài khoản đã xoá" | 🔜 D-34 |

---

## BR-MEDIA — Ảnh

| Mã | Quy tắc | |
|---|---|---|
| BR-MEDIA-01 | Bài viết có thể kèm ảnh hoặc không | ✅ D-10 |
| BR-MEDIA-02 | Tối đa 4 ảnh, định dạng jpg / png / webp. Ảnh gốc chọn từ máy ≤ 15MB | ✅ D-31, D-82 |
| BR-MEDIA-03 | Tự xoá metadata (EXIF, nhất là toạ độ GPS) khi tải lên | ✅ D-20 |
| BR-MEDIA-04 | Ảnh lưu tối đa ~4 megapixel, định dạng webp. Trình duyệt thu nhỏ trước khi gửi; server luôn xử lý lại (xoay theo EXIF, xoá metadata, sRGB) | ✅ D-82 |
| BR-MEDIA-05 | Ảnh được duyệt cùng bài | ✅ D-31 |
| BR-MEDIA-06 | Bình luận chưa có ảnh trong MVP | ✅ D-31 |
| BR-MEDIA-07 | Mỗi người chỉ được giữ một số ảnh tải lên chưa gắn bài cùng lúc; SA cấu hình | ✅ D-97 |
