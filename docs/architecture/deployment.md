# Triển khai

> Trạng thái: ✅ đã chọn **phương án A** (D-44). Tiêu chí đã chốt: **0 đồng**, dùng tên miền phụ miễn phí (D-37).
> Số liệu tra ngày 28/11/2026 từ trang giá và bài so sánh. Gói miễn phí thay đổi thường xuyên, nên kiểm tra lại trước khi triển khai.

## Ràng buộc kỹ thuật ảnh hưởng đến lựa chọn

- NestJS không chạy được trên Cloudflare Workers (D-28), cần nơi chạy Node.
- Ổ đĩa của backend ở gói miễn phí thường **mất dữ liệu sau mỗi lần triển khai lại**, nên ảnh phải lưu ở dịch vụ lưu trữ file riêng.
- Có các việc chạy theo thời gian: huỷ yêu cầu xem danh tính sau 72h, nhắc lại yêu cầu khẩn sau 1h (BR-ANON-11, 12), hết hạn khoá tài khoản.
- Cần gửi email (báo khẩn cho Super Admin).

## Các thành phần

| Thành phần | Ứng viên | Gói miễn phí (đã tra) | Ghi chú |
|---|---|---|---|
| Frontend Next.js | **Vercel Hobby** | Miễn phí, chỉ cho mục đích cá nhân, không thương mại | Nền tảng chính chủ của Next.js |
| | Cloudflare (OpenNext) | 10ms CPU / request, 100k request / ngày | Adapter chưa tới 1.0 |
| Backend NestJS | **Vercel (serverless function)** | Theo gói Hobby | Khởi động nhanh. Không có tiến trình chạy nền, cần cron bên ngoài |
| | Render free | 512MB RAM, 0.1 vCPU; **ngủ sau 15 phút**, đánh thức mất 30–50 giây | Là server Node bình thường |
| | Koyeb free | Ngủ sau khoảng 1 giờ | Từ 02/2026 yêu cầu thẻ, tạm giữ 29 USD |
| Database PostgreSQL | **Neon free** | 0.5GB; tự ngủ sau 5 phút, dậy trong vài trăm ms | |
| | Supabase free | 500MB DB; **tạm dừng cả project sau 1 tuần** không dùng | |
| Lưu ảnh | **Cloudflare R2** | 5GB (theo trang chính thức), không tính phí băng thông tải xuống | |
| Gửi email | **Resend** | Khoảng 100 email / ngày, 3.000 / tháng (nguồn bên thứ ba) | Đủ cho báo khẩn |
| Việc theo lịch | **GitHub Actions (schedule)** hoặc kiểm tra khi có request | Miễn phí với repo public | Chỉ cần nếu backend là serverless |

## Phương án

**A. Vercel (frontend + backend) + Neon + R2 + Resend** ✅ ĐÃ CHỌN
- Ưu: không có cảnh người đầu tiên chờ 30–50 giây; frontend và backend cùng nền tảng nên chuyển tiếp `/api/*` (D-38) đơn giản; tất cả 0 đồng.
- Nhược: backend serverless nên không có bộ hẹn giờ chạy nền. Các việc theo thời gian xử lý bằng cách kiểm tra khi có request (yêu cầu quá 72h thì coi như đã huỷ) cộng một cron bên ngoài cho việc nhắc email.

**B. Vercel (frontend) + Render (backend) + Neon + R2 + Resend**
- Ưu: backend là server Node đầy đủ, chạy bộ hẹn giờ được.
- Nhược: sau 15 phút không có ai dùng, người vào đầu tiên chờ 30–50 giây. Bộ hẹn giờ cũng không chạy trong lúc server ngủ, nên vẫn cần cách xử lý như phương án A.
