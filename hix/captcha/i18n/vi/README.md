# hix/captcha

Middleware captcha chọn điểm và đóng gói giao thức tuyến dành cho máy chủ RPC `hix`.

Sau khi gắn middleware định tuyến HTTP, tự động xử lý việc phát đề tại `POST /captcha`; và khi hàm xử lý RPC gọi `extract_captcha`, giải mã tọa độ nhấp của người dùng từ phần tải mở rộng của yêu cầu theo lô, gọi lớp xác minh bên dưới, đồng thời tự động phát đề mới và khung trạng thái `Captcha` khi thất bại hoặc thiếu dữ liệu.

Công cụ captcha hạt bên dưới xem tại [captcha](https://github.com/anydb-run/api/tree/main/captcha), kho lưu trữ seed không trạng thái dựa trên Valkey/Redis xem tại [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Ví dụ sử dụng

Nhập vào trong `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Gắn middleware captcha và trích xuất xác minh tại các endpoint RPC được bảo vệ:

```moonbit
// Khởi tạo thực thể captcha bên dưới và gắn middleware (mặc định lắng nghe POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Gọi trình trích xuất bên trong các giao diện RPC cần xác minh người-máy
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Mô tả giao diện

### Middleware và trình trích xuất

- `DEFAULT_CAPTCHA_PATH`: Đường dẫn tạo thử thách mặc định `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: Số byte tối đa cho phép của phần tải mở rộng câu trả lời nhấp
- `CaptchaLayer(cap, path?)`: Thực hiện `@srv.Layer`, chặn `POST <path>` trả về thử thách mã hóa `icode` và đặt `Cache-Control: no-store`, đồng thời tiêm backend xác minh cho RPC phía sau
- `Captcha()`: Kiểu đánh dấu captcha đã qua xác minh
- `extract_captcha(ctx)`: Giải mã câu trả lời nhấp từ `ctx.captcha_answer()` và xác minh (chỉ xác minh một lần cho cùng một lô); khi thiếu hoặc xác minh thất bại, tạo thử thách mới và ném ra `Status(Captcha, ...)` kèm theo phần tải mã hóa

### Hỗ trợ giao thức tuyến và mã hóa

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: Kiểu bao bọc seed captcha cố định 16 byte
- `WireKind` / `WireRound` / `WireChallenge`: Cấu trúc giao thức tuyến của thử thách tương thích với `Captcha.hix` phía frontend, hỗ trợ `icode_encode()` và `icode_decode(bytes, limit?)`
- `ClickAnswer`: Cấu trúc câu trả lời do frontend gửi, bao gồm `seed` và mảng tọa độ `clicks`
- `encode_challenge(ch)`: Chuyển đổi `@captcha.Challenge` thành `WireChallenge` và mã hóa thành byte
- `decode_click_answer(bytes)`: Giải mã câu trả lời của client và trả về `(seed, Array[@captcha.Click])`
