# API: Đăng nhập

> Trạng thái: ✅ đã chốt (D-01, D-38, D-79).
> Quy ước chung: [README.md](README.md). Thiết kế phiên: [system-overview.md](../architecture/system-overview.md#2-phiên-đăng-nhập--d-79).

## Cookie

| Cookie | Nội dung | Thuộc tính | Sống |
|---|---|---|---|
| `__Host-session` | Mã phiên ngẫu nhiên 32 byte | `HttpOnly; Secure; SameSite=Lax; Path=/` | 30 ngày trượt (D-79) |
| `__Host-oauth` | `state` + PKCE `code_verifier` + đường dẫn quay lại, có ký | `HttpOnly; Secure; SameSite=Lax; Path=/` | 10 phút, xoá sau callback |

Tiền tố `__Host-` buộc trình duyệt chỉ nhận cookie khi có `Secure`, `Path=/` và **không** có `Domain`, nên tên miền con hay trang khác không ghi đè được cookie phiên.

---

### GET /auth/google

| | |
|---|---|
| Mục đích | Bắt đầu đăng nhập Google |
| Quyền | Công khai |
| Use case | UC-04 |

Query: `next` (đường dẫn quay lại sau đăng nhập). **Chỉ nhận đường dẫn tương đối** bắt đầu bằng `/` và không bắt đầu bằng `//`; sai thì bỏ qua, dùng `/`. Chặn lỗi chuyển hướng mở (open redirect).

Xử lý: tạo `state`, `code_verifier`, ghi vào cookie `__Host-oauth`, chuyển hướng `302` sang Google với `scope=openid email profile`, `prompt=select_account`.

### GET /auth/google/callback

| | |
|---|---|
| Mục đích | Google trả về sau khi người dùng đồng ý |
| Quyền | Công khai |
| Use case | UC-04 |
| Quy tắc | D-01, D-02, BR-ACC-03 |
| Ghi nhật ký | `USER_REGISTERED` (chỉ khi tạo tài khoản mới) |

Đây là trang trình duyệt điều hướng tới, nên **kết quả là chuyển hướng**, không phải JSON.

1. Kiểm tra `state` khớp cookie, đổi `code` lấy token kèm `code_verifier`.
2. Kiểm tra ID token: chữ ký, `aud`, `iss`, hạn; **`email_verified` phải là `true`**.
3. Tìm người dùng theo `google_sub` (không theo email, vì email Google đổi được). Có thì cập nhật email nếu đã đổi. Chưa có thì tạo mới (`role = USER`, chưa qua hồ sơ). Tài khoản đã xoá không còn `google_sub` nên đăng nhập lại sẽ tạo tài khoản mới (BR-ACC-03).
4. Gán role mỗi lần đăng nhập: email trong `SUPER_ADMIN_EMAILS` → `SUPER_ADMIN`; trong `moderator_emails` còn hiệu lực → `MODERATOR`; còn lại → `USER`.
5. Tạo phiên (lưu bản băm), đặt cookie `__Host-session`, xoá `__Host-oauth`.
6. Chuyển hướng: chưa qua hồ sơ → `/ho-so-lan-dau`; còn lại → `next`.

Lỗi (sai `state`, người dùng huỷ, email chưa xác minh): chuyển hướng về `/dang-nhap?loi=<mã>`.

### POST /auth/logout

Quyền: đã đăng nhập. Huỷ phiên hiện tại (đặt `revoked_at`), xoá cookie. Response `204`.

### GET /auth/me

| | |
|---|---|
| Mục đích | Frontend biết ai đang đăng nhập và được làm gì |
| Quyền | Công khai (chưa đăng nhập thì `data` là `null`) |

```json
{
  "data": {
    "id": "0193…",
    "email": "lan@gmail.com",
    "displayName": "Lan",
    "avatarUrl": "…",
    "role": "USER",
    "permissions": ["post.create", "comment.create", "reaction.create", "report.create"],
    "profileCompleted": true,
    "renameRequired": false,
    "displayNameChangeableAt": "2026-12-20T00:00:00.000Z",
    "block": { "until": "2026-11-30T08:00:00.000Z", "reason": "…" },
    "deletionRequest": null
  }
}
```

- `permissions` lấy từ bảng quyền trong `shared` (D-62); frontend dùng để ẩn / hiện nút, **backend vẫn kiểm tra lại**.
- `block` là `null` khi không bị khoá. Có thì frontend hiện thanh thông báo khoá (BR-BLOCK-04).
- Mỗi request đã đăng nhập, phiên được gia hạn nếu đã cũ hơn 1 ngày (D-79), không riêng endpoint này.
