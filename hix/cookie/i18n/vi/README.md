# hix/cookie

Middleware cấp phát Cookie thiết bị không trạng thái (tên mặc định `i`), tự động gia hạn và trích xuất danh tính người dùng bất đồng bộ.

Mỗi định danh thiết bị được mã hóa thành chuỗi base64url 26 ký tự gồm 16 byte số ngẫu nhiên mật mã và 3 byte mã hóa số ngày cấp phát. Lần truy cập đầu tiên sẽ tự động phát Cookie dài hạn `HttpOnly`, sau khi đạt khoảng thời gian gia hạn sẽ tự động gia hạn luân phiên, đồng thời hỗ trợ tải lười ID phiên người dùng theo yêu cầu.

Nếu cần tự động trích xuất tên miền có thể đăng ký eTLD+1 dựa trên danh sách hậu tố công cộng để chia sẻ Cookie giữa các tên miền con, vui lòng kết hợp với [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Ví dụ sử dụng

Trong `moon.pkg`, nhập vào:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Cấu hình middleware và trích xuất định danh thiết bị cùng danh tính người dùng trong hàm xử lý RPC:

```moonbit
// Xây dựng middleware có hàm gọi lại truy vấn danh tính người dùng
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Trả về 0UL nếu là khách, giá trị khác không là ID người dùng đã đăng nhập
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Trích xuất theo yêu cầu trong hàm xử lý RPC (kết quả được tự động lưu cache trong cùng một lô)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Mô tả giao diện

### Middleware và chính sách tên miền

- `CookieI()`: Tạo middleware Cookie thiết bị mặc định (tên `"i"`, chỉ tên miền hiện tại, gia hạn mặc định 12 ngày)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Tạo và gắn hàm gọi lại phân giải danh tính người dùng bất đồng bộ, hàm sau nhận thêm `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Cấu hình tên Cookie, chính sách tên miền, thuộc tính `Secure` và có tin cậy `X-Forwarded-Host` hay không
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Thiết lập khoảng thời gian gia hạn và nguồn đồng hồ
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Thiết lập hoặc thay thế bộ phân giải danh tính người dùng bất đồng bộ cho thực thể đã có
- `CookieI::wrap(next)`: Thực hiện `@srv.Layer`, đưa định danh thiết bị và hàm gọi lại truy vấn vào thuộc tính yêu cầu, đồng thời ghi `Set-Cookie` theo yêu cầu
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Định nghĩa chính sách `Domain` kiểu Host-Only, tên miền cố định hoặc phân giải tùy chỉnh

### Trích xuất danh tính và kiểu dữ liệu

- `extract_device(ctx)`: Trích xuất `DeviceId` của lô hiện tại, nếu chưa gắn middleware sẽ tạm tạo định danh mới
- `extract_guest_uid(ctx)`: Gọi hàm gọi lại truy vấn đã cấu hình để trích xuất `GuestUid` (chưa đăng nhập là `0`), và chia sẻ cache trong lô với `extract_uid`
- `extract_uid(ctx)`: Trích xuất `Uid` của người dùng đã đăng nhập, nếu truy vấn trả về `0` sẽ ném ra lỗi trạng thái `NeedSignin`
- `DeviceId`: Cung cấp `to_bytes()`, `to_base64()` (khóa định tuyến 22 ký tự), `is_new()` và `is_renewed()`
- `Uid` / `GuestUid`: Kiểu bao bọc danh tính người dùng, lấy định danh `UInt64` thông qua `val()`
- `CookieError`: Lỗi xác minh cấu hình, bao gồm `BadDomain`, `BadName` và `message()`

### Mã hóa và hàm hỗ trợ hằng số

- `b64url_encode(data)` / `b64url_decode(str)`: Mã hóa và giải mã base64url không có padding
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Các hàm hỗ trợ chuẩn hóa và kiểm tra cú pháp tên miền
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Các hằng số về tên Cookie mặc định, số giây gia hạn mặc định, số byte định danh thiết bị và giới hạn thời gian hiệu lực
