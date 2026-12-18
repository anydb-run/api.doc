# demo/app

Gói lắp ráp định tuyến cốt lõi cho ứng dụng ví dụ full-stack đa mục tiêu, hỗ trợ chạy trên Native và Cloudflare Workers.

Tích hợp các dịch vụ RPC `/todo` và `/probe` do trình tạo mã tạo ra, điểm cuối kiểm tra sức khỏe `/health`, captcha nhấp chuột, cookie thiết bị, giới hạn thân yêu cầu, CORS, phân giải IP thực và middleware nhật ký chuỗi liên kết.

Xem định nghĩa giao diện ví dụ tại [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) và [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), xem mã được tạo tại [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Ví dụ sử dụng

Nhập vào trong `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Xây dựng dịch vụ định tuyến và gắn vào máy chủ HTTP chủ:

```moonbit
// Xây dựng thực thể dịch vụ bằng bộ lưu trữ captcha trong bộ nhớ mặc định
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Hoặc truyền rõ ràng bộ lưu trữ captcha tùy chỉnh (ví dụ @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Chạy kiểm thử tích hợp toàn phần để xác minh kiểm tra sức khỏe, captcha, RPC hàng loạt, đẩy luồng và giao diện thăm dò:

```bash
moon test demo/app
```

## Mô tả giao diện

- `DEFAULT_BODY_LIMIT`: Giới hạn tối đa byte của thân yêu cầu mặc định, cố định ở mức 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: Xây dựng `@srv.Service` hoàn chỉnh bằng bộ lưu trữ captcha trong bộ nhớ, tự động tạo ngẫu nhiên nếu không cung cấp muối có độ dài hợp lệ
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: Xây dựng dịch vụ định tuyến bằng bất kỳ backend lưu trữ nào triển khai `@captcha.Store`, lần lượt gắn kiểm tra sức khỏe, định tuyến RPC được tạo và `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog`
- `reset_demo_state()`: Đặt lại trạng thái lưu trữ danh sách việc cần làm trong bộ nhớ của ví dụ (dùng để cách ly kiểm thử)
