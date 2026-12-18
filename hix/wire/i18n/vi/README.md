# hix/wire

`hix` – Định nghĩa giao thức đường truyền nhị phân RPC và thư viện mã hóa/giải mã khung zero-copy.

Định nghĩa định dạng đường truyền cho yêu cầu theo lô phía client `CallLi` (mã hóa `icode`) và khung phản hồi luồng phía server `Frame`, tích hợp sẵn mã hóa/giải mã số nguyên không dấu độ dài biến đổi LEB128, ánh xạ liệt kê trạng thái và kiểm tra ranh giới lô.

Xem triển khai điều phối thời điểm chạy tại [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Ví dụ sử dụng

Nhập vào trong `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Xây dựng yêu cầu theo lô, kiểm tra và mã hóa/giải mã khung phản hồi:

```moonbit
// Xây dựng lệnh gọi theo lô chứa dữ liệu mở rộng và kiểm tra ranh giới
let batch = @wire.CallLi(
  [1U],
  [7U],
  [b"\xaa\xbb"],
  extra_li=[@wire.CallExtra(CaptchaAnswer, b"ans")],
)
if batch.check() is None {
  let req_bytes = batch.icode_encode()
  let decoded_req = @wire.CallLi::icode_decode(req_bytes)
  ignore(decoded_req)
}

// Mã hóa và duyệt các khung phản hồi theo luồng
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Mô tả giao diện

### Yêu cầu theo lô và phần mở rộng

- `CallLi(id_li, func_li, arg_li, extra_li?)`: mô tả lệnh gọi theo lô đi kèm trong một yêu cầu HTTP duy nhất, hỗ trợ kiểm tra tính hợp lệ của tham số `icode_encode()`, `icode_decode(bytes, limit?)` và `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: tải trọng mở rộng đính kèm cho toàn bộ yêu cầu lô, gồm các trường `kind` và `data`
- `ExtraKind`: liệt kê loại phần mở rộng, hiện có `CaptchaAnswer` và phương thức chuyển đổi `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: hằng số byte cho loại phần mở rộng câu trả lời captcha
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: giới hạn mặc định cho số lệnh gọi tối đa trong một lô, độ dài tối đa của một tham số và kích thước tổng của thân yêu cầu

### Khung phản hồi và máy trạng thái

- `Frame(call_id, state, payload)`: cấu trúc khung phản hồi RPC đơn, định dạng `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: mã hóa thành `Bytes` hoặc ghi nối tiếp trực tiếp vào `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: giải mã một khung từ vị trí lệch được chỉ định hoặc cắt lát tải trọng zero-copy, trả về vị trí lệch của khung tiếp theo
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: giải mã toàn bộ khung phản hồi hoặc duyệt theo từng khung bằng hàm gọi lại (dừng sớm khi hàm gọi lại trả về `false`)
- `State`: liệt kê trạng thái khung, bao gồm `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`, cung cấp `to_byte()`, `from_byte(b)` và `is_terminal()`
- `FrameError`: kiểu lỗi khi giải mã khung, bao gồm `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` và `message()`
