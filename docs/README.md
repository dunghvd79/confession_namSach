# Tài liệu dự án Confession THPT

> Giai đoạn hiện tại: **Phân tích & thiết kế** (chưa code).
> Cập nhật: 28/11/2026

## Cấu trúc thư mục

| Thư mục | Nội dung | Trạng thái |
|---|---|---|
| [project/](project/) | Tổng quan, phạm vi, lộ trình, **nhật ký quyết định**, câu hỏi còn mở | Đang làm |
| [requirements/](requirements/) | Actor & phân quyền, quy tắc nghiệp vụ, yêu cầu chức năng / phi chức năng | Đang làm |
| [use-cases/](use-cases/) | Đặc tả use case theo từng actor | Chưa bắt đầu |
| [sequences/](sequences/) | Sơ đồ tuần tự, vòng đời (state machine) của bài viết, bình luận | Chưa bắt đầu |
| [database/](database/) | Mô hình dữ liệu, ERD, từ điển dữ liệu | Chưa bắt đầu |
| [architecture/](architecture/) | Kiến trúc hệ thống, lựa chọn công nghệ | Chưa bắt đầu |
| [api/](api/) | Đặc tả API | Chưa bắt đầu |
| [ui/](ui/) | Danh sách màn hình, wireframe, luồng điều hướng | Chưa bắt đầu |
| [testing/](testing/) | Kế hoạch kiểm thử, test case | Chưa bắt đầu |

## Nên đọc theo thứ tự

1. [project/overview.md](project/overview.md): dự án là gì, MVP gồm gì
2. [project/decisions.md](project/decisions.md): những gì đã chốt
3. [requirements/actors-and-permissions.md](requirements/actors-and-permissions.md): ai được làm gì
4. [requirements/business-rules.md](requirements/business-rules.md): quy tắc chi tiết
5. [project/open-questions.md](project/open-questions.md): việc cần chốt tiếp
6. [project/lessons-learned.md](project/lessons-learned.md): các lỗi hay gặp và checklist tránh lỗi

## Quy ước

- Ký hiệu trạng thái: ✅ Đã chốt · ⏳ Đề xuất, chờ chốt · 🔜 Để sau (ngoài MVP)
- Mỗi quyết định có mã `D-xx`, mỗi quy tắc nghiệp vụ có mã `BR-xxx`, mỗi câu hỏi mở có mã `Q-xx`. Tài liệu khác tham chiếu theo mã.
- Khi chốt một điều mới: ghi vào [decisions.md](project/decisions.md) trước, sau đó cập nhật các tài liệu liên quan và xoá câu hỏi tương ứng khỏi [open-questions.md](project/open-questions.md).
