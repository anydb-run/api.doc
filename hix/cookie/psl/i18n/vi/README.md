# hix/cookie/psl

Phân tích tên miền có thể đăng ký và mở rộng chiến lược miền Cookie dựa trên danh sách hậu tố công cộng.

Bóc tách hậu tố công cộng đa cấp và kiểm tra cổng cùng ký tự không hợp lệ dựa trên thư viện quy tắc tích hợp, cung cấp chiến lược `CookieDomain` chia sẻ Cookie tự động xuyên subdomain cho [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Ví dụ sử dụng

Import trong `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Tự động trích xuất tên miền có thể đăng ký của yêu cầu và chia sẻ Cookie thiết bị:

```moonbit
// Tự động đặt Cookie Domain của api.example.com.cn thành example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Phân tích và xác thực tên miền có thể đăng ký riêng biệt
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Mô tả giao diện

- `auto_tld()`: Trả về chiến lược `@cookie.CookieDomain` tính động tên miền có thể đăng ký eTLD+1 theo miền yêu cầu, khi gặp tên miền đơn nhãn, IP hoặc hậu tố công thuần túy thì rơi về Host-Only
- `fixed(domain)`: Xác thực đầu vào có phải là tên miền có thể đăng ký hợp lệ và không phải hậu tố công cộng không, nếu hợp lệ thì xây dựng `@cookie.CookieDomain` cố định, ngược lại ném ra `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: Phân tích eTLD+1 tương ứng với tên máy chủ được chuẩn hóa (bỏ cổng, dấu chấm cuối và chuyển thành chữ thường), nếu đầu vào là IP, localhost, hậu tố công thuần túy hoặc sai cú pháp thì trả về `None`
