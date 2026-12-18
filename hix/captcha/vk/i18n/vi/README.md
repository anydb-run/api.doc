# hix/captcha/vk

Backend lưu trữ hạt giống captcha nhấp chuột không trạng thái dựa trên Redis / Valkey.

Triển khai đặc trưng `Store` của [captcha](https://github.com/anydb-run/api/tree/main/captcha), ghi hạt giống dạng thập lục phân của các thử thách đã phát hành vào Valkey hoặc Redis với khóa có TTL, đồng thời thực hiện xóa nguyên tử khi xác minh để chống phát lại, phù hợp với dịch vụ đa thực thể và triển khai không trạng thái trên Cloudflare Workers.

Xem [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) để biết về middleware captcha và đóng gói giao thức tuyến, xem [vk](https://github.com/anydb-run/api/tree/main/vk) để biết về client Valkey.

## Ví dụ sử dụng

Nhập vào trong `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

Truyền một thực thể client bất kỳ triển khai `@vk_client.Executor` để xây dựng bộ lưu trữ và kết nối với dịch vụ captcha:

```moonbit
// Xây dựng bộ lưu trữ bằng client Valkey hoặc client Peer (tiền tố khóa mặc định là "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## Mô tả giao diện

- `VkCaptchaStore(exec, prefix?)`: Xây dựng bộ lưu trữ captcha dựa trên `@vk_client.Executor`, tiền tố khóa mặc định là `"cap:"`
- `Store::put(seed, ttl_s~)`: Thực hiện `SET <prefix><hex_seed> 1 EX <ttl_s>` để ghi hạt giống chờ xác minh
- `Store::del(seed)`: Thực hiện `DEL <prefix><hex_seed>` để tiêu thụ hạt giống và trả về kết quả có tồn tại hay không, mọi ngoại lệ truyền tải hoặc giao thức ở tầng dưới đều được chuyển đổi thành `StoreError`
