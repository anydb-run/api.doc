# log

Thư viện nhật ký có cấu trúc đa nền tảng (hỗ trợ `native`, `wasm`, `wasm-gc`, `js`), không phụ thuộc vào gói nội bộ nào, thời gian đo được thống nhất theo đơn vị mili giây và giữ lại một chữ số thập phân (ví dụ `ms=0.3`), hỗ trợ lọc theo phạm vi module, tự động nâng mức cảnh báo đối với yêu cầu/truy vấn chậm, đồng thời tích hợp liền mạch với HTTP, `hix` RPC, PostgreSQL và Valkey.

## Tính năng cốt lõi

- **Đầu ra an toàn trên nhiều nền tảng**: `native`/`js` mặc định xuất ra đầu ra tiêu chuẩn, `wasm`/`wasm-gc` mặc định dùng triển khai rỗng (để tránh kéo theo lệnh nhập `spectest`); trên Cloudflare Workers, [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) sẽ tự động gắn các phương thức `console.debug`/`log`/`warn`/`error` của môi trường chủ.
- **Định dạng thời gian đo được thống nhất (ms, giữ lại một chữ số thập phân)**: Nhờ `@exec.now_us()` và `@log.us_to_ms(...)` thu thập thời gian đơn điệu ở độ phân giải micrô giây, sau đó `@log.ms` và `format_ms` thống nhất hiển thị thành giá trị mili giây giữ lại một chữ số thập phân (ví dụ `ms=0.3`, `ms=12.0`).
- **Hỗ trợ hai định dạng**: Hỗ trợ định dạng `Text` dễ đọc (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) và định dạng `Json` một dòng (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Cấp độ theo phạm vi và ngưỡng chậm**: Hỗ trợ `Level` toàn cục (`Debug` / `Info` / `Warn` / `Error` / `Off`), kiểm soát theo từng phạm vi bằng `set_scope_level`, cũng như cấu hình bằng `set_slow_ms` hoặc qua các biến môi trường (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Tự động đo lường và ghi log toàn chuỗi**:
  - **HTTP**: `@mw.TraceLog::with_log()` tự động ghi lại phương thức yêu cầu `[http]` (`GET`/`PUT`/`POST` v.v.), đường dẫn, chuỗi truy vấn, mã trạng thái, `ok`, IP máy khách và thời gian thực hiện `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` kết hợp với `hix/gen` tự động ghi lại tên hàm `[rpc]`, ID lời gọi, tham số yêu cầu đã giải mã (`#derive(Debug)`), trạng thái và mã trạng thái phản hồi, lỗi nghiệp vụ, `ok` và thời gian thực hiện `ms`.
  - **PostgreSQL**: `@pg` tự động ghi lại nút `[pg]`, tên cơ sở dữ liệu, SQL, danh sách tham số, `ok`, lỗi và thời gian thực hiện `ms`.
  - **Valkey**: `@vk` tự động ghi lại nút `[vk]`, tóm tắt lệnh hoặc pipeline, tham số (tự động che mật khẩu trong `AUTH` và `HELLO ... AUTH` bằng `"***"`), `ok`, lỗi và thời gian thực hiện `ms`.

## Bắt đầu nhanh

```moonbit
// Khởi tạo bằng mã (cấp độ mặc định là Off, để tránh ảnh hưởng đến kiểm thử và benchmark)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// Hoặc khởi tạo từ biến môi trường (ví dụ LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
