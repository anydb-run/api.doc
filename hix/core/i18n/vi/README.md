# hix/core

`hix` là thời gian chạy cốt lõi RPC phía máy chủ, chịu trách nhiệm giải mã yêu cầu theo lô, điều phối đồng thời các lệnh gọi con và ghi trả khung phản hồi theo luồn theo thứ tự hoàn thành.

Điều phối việc ghi `Set-Cookie` và tiêu đề phản hồi thông qua hàng rào ghi tiêu đề; tái sử dụng kết quả trích xuất bất đồng bộ như thông tin xác thực, mã xác minh trong cùng một lô thông qua bộ đệm ngữ cảnh lô; tự động hủy các tác vụ chưa hoàn thành khi máy khách ngắt kết nối hoặc hết thời gian chờ.

Xem [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) để biết định nghĩa giao thức truyền thông trực tuyến, xem [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) để biết nền tảng dịch vụ HTTP.

## Ví dụ sử dụng

Nhập vào trong `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Triển khai `RpcHandler` và gắn làm dịch vụ HTTP:

```moonbit
priv struct MyApi {
  ext_user : @core.ExtKey[String]
}

impl @core.RpcHandler for MyApi with fn func_meta(_self, func_id) {
  match func_id {
    1U => { is_stream: false, writes_head: false, name: "echo", }
    2U => { is_stream: false, writes_head: true, name: "signin", }
    3U => { is_stream: true, writes_head: false, name: "ticks", }
    _ => @core.FuncMeta::default()
  }
}

impl @core.RpcHandler for MyApi with fn call(self, ctx, func_id, _call_id, arg, tx) {
  match func_id {
    1U => {
      // Nhiều lần gọi trong cùng một lô chia sẻ kết quả của cùng một bộ trích xuất
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // Sau khi khai báo writes_head, có thể ghi an toàn vào tiêu đề phản hồi và Cookie
      @core.SetCookie(ctx).set_max("sid", "tok")
      @core.SetHeader(ctx).set("X-Role", "member")
      tx.send_ok("ok")
    }
    3U => {
      let stx : @core.StreamTx[UInt32] = @core.StreamTx(tx)
      for i in 0U..<5U {
        if !stx.send(i) {
          break
        }
      }
      tx.send_status(StreamEnd)
    }
    _ => tx.send_status(MissFunc)
  }
}

// Gắn vào bộ định tuyến và cấu hình tham số xử lý lô
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Mô tả giao diện

### Điều phối và cấu hình dịch vụ

- `RpcHandler`: đặc trưng phân phối điểm cuối phía máy chủ, bao gồm `func_meta(func_id)` và `call(ctx, func_id, call_id, arg, tx)` bất đồng bộ
- `FuncMeta`: siêu dữ liệu điều phối tĩnh của hàm, chứa các trường `is_stream`, `writes_head` và `name`, có thể tạo giá trị mặc định bằng `FuncMeta::default()`
- `RpcConfig`: cấu hình giới hạn lô và thời gian chờ, bao gồm `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` và `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: tính toán giới hạn byte của thân yêu cầu, bao gồm cả chi phí siêu dữ liệu
- `RpcService(handler, cfg?)`: bao bọc `RpcHandler` thành `@srv.Service`, nhận yêu cầu theo lô `PUT` và trả về khung theo luồn
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: thời gian chờ mặc định (mili giây) cho hàng rào ghi tiêu đề phản hồi

### Ngữ cảnh lô và bộ trích xuất

- `Ctx(req, extra_li?, resp_headers?)`: ngữ cảnh thực thi được chia sẻ cho một yêu cầu HTTP theo lô duy nhất
- `Ctx::extract(key, loader)`: thực hiện `loader` chỉ một lần trong cùng một lô theo khóa định kiểu `ExtKey[T]` và lưu kết quả hoặc lỗi vào bộ đệm
- `ExtKey()`: cấp phát khóa loại bộ trích xuất lô duy nhất toàn cục
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: đọc tiêu đề yêu cầu cơ sở, tên miền, IP máy khách đã phân giải, thuộc tính yêu cầu và biến môi trường
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: đọc tải trọng mở rộng lô hoặc câu trả lời mã xác minh theo loại byte
- `Ctx::resp_headers()`: lấy tập hợp tiêu đề phản hồi sẽ được gửi sau khi hàng rào ghi được giải phóng
- `ClientIp` / `extract_client_ip(ctx)`: trích xuất IP máy khách đã được xử lý bởi `@mw.RealIp` hoặc phân giải từ địa chỉ đối phương, `to_string()` chuyển thành chuỗi
- `SetHeader(ctx)`: cung cấp `set(name, value)` và `append(name, value)` để ghi vào tiêu đề phản hồi
- `SetCookie(ctx)`: cung cấp `set(attr)`, `set_max(name, value, domain?)` và `del(name, domain?)` để ghi `Set-Cookie`

### Khung phản hồi và gửi theo luồn

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: gửi khung trạng thái thành công và giá trị trả về được mã hóa bằng `icode`
- `FrameTx::send_err(err)`: gửi khung lỗi nghiệp vụ và giá trị lỗi được mã hóa bằng `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: gửi khung trạng thái giao thức được chỉ định và tự động giải phóng hàng rào ghi
- `FrameTx::release_head()` / `FrameTx::is_closed()`: giải phóng hàng rào ghi thủ công hoặc kiểm tra xem máy khách đã ngắt kết nối hay chưa
- `StreamTx(tx)`: bao bọc `FrameTx` thành bộ gửi luồn phía máy chủ, cung cấp `send(item)`, `send_raw(payload)` và `is_closed()`
- `StatusError`: ngoại lệ trạng thái do bộ trích xuất hoặc logic hỗ trợ ném ra, bao gồm `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` và `message()`
