# conn

Động cơ kết nối lớp dưới được chia sẻ giữa PostgreSQL và Valkey, cung cấp đường ống Leader-Follower hợp nhất vi lô kép toàn phần, vùng đệm kết nối khởi tạo đơn lẻ theo khóa và vùng đệm kết nối semaphore có giới hạn.

Tập hợp việc đọc ghi socket kép toàn phần, hợp nhất ghi bất đồng bộ, ghi hàng loạt bằng `@rt.pause()`, giải mã và phân phối phản hồi Leader-Follower, bỏ qua yêu cầu đã hủy đồng thời và kiểm soát giao dịch độc quyền vào cùng một gói, giúp client giao thức lớp trên tập trung vào phân tích khung và tầng ngữ nghĩa. Vùng đệm đọc luồng trượt lớp dưới `ReadBuf` nằm tại [buf](https://github.com/anydb-run/api/tree/main/buf).

## Ví dụ sử dụng

Nhập vào trong `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Xây dựng đường ống kép toàn phần tổng quát dựa trên lớp truyền tải và bộ chuyển đổi mã hóa/giải mã giao thức, đồng thời tái sử dụng kết nối theo địa chỉ nút trong vùng đệm kết nối:

```moonbit
// Thích ứng giao thức luồng khung yêu cầu và phản hồi thông qua Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Thực thi đồng thời kép toàn phần, tự động hợp nhất vi lô các yêu cầu kế bên khi ghi vào bên trong
let reply = pipe.execute(wire_bytes, req)

// Lưu trữ kết nối theo địa chỉ, kết nối đầu tiên đồng thời tự động hợp nhất đơn lẻ
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Thiết kế và hiệu năng

- Hợp nhất vi lô khi ghi: Trong cửa loại trừ lẫn nhau của việc ghi, trước tiên lưu khung cần gửi vào bộ đệm và dùng `@rt.pause()` nhường lại lát lập lịch vi tác vụ hiện tại, gộp các thông điệp do các coroutine đồng thời trong cùng vòng gửi đến thành một lần ghi duy nhất, giới hạn trên được quy định bởi `WRITE_COALESCE_LIMIT`, giúp giảm số lần gọi hệ thống và tương tác khứ hồi tại thời điểm chạy biên
- Hội tụ đọc Leader-Follower: Tại cùng một thời điểm, chỉ có một coroutine dẫn đường đọc luồng truyền tải, lần lượt chuyển giao cho yêu cầu đứng đầu hàng hoặc bỏ qua các yêu cầu đã bị hủy, đánh thức người chờ tiếp theo trước khi hoàn tất hoặc thoát ra, tránh tranh giành giữa các trình đọc và lệch vị trí đường ống
- Kiểm soát độc quyền giao dịch: `with_exclusive` chặn các yêu cầu đồng thời thông thường tiếp theo cho đến khi giao dịch hoặc thao tác hàng loạt hội tụ, ngăn các coroutine khác trộn ghi vào luồng giao dịch

## Giải thích giao diện

### Bộ chuyển đổi giao thức và đường ống kép toàn phần

- `Codec[Req, Resp]` và `StepResult[Resp]`: Tách rời đầu vào nhị phân theo khối và việc xác định hoàn tất yêu cầu thông qua `feed`, `step`, `on_fatal`; `StepResult` bao gồm `NeedMore`, `Done(Resp)`, `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: Tạo đường ống kết nối kép toàn phần
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: Nộp lát cắt byte hoặc ghi trực tiếp vào `@buf.ByteBuf` dùng chung và chờ phản hồi
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: Kiểm soát độc quyền giao dịch, bơm và đẩy khung theo từng bước và chờ hàng đợi ghi rảnh
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: Truy vấn trạng thái đường ống và hội tụ lỗi

### Vùng đệm kết nối và phân loại lỗi

- `Pool(is_closed~, close_conn~, closed_error~)`: Vùng đệm kết nối tái sử dụng khởi tạo đơn lẻ theo khóa, cung cấp `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()`, `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: Vùng đệm kết nối cho mượn và trả lại có giới hạn dựa trên semaphore, hỗ trợ kiểm tra sức khỏe khi trả lại và `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()`, `close()`
- `classify_error(err)` và `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): Phân loại lỗi lớp dưới thành các danh mục lỗi thống nhất

Mã nguồn và bài kiểm tra xem tại [conn](https://github.com/anydb-run/api/tree/main/conn).
