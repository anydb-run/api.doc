# pg

Client PostgreSQL bất đồng bộ triển khai hoàn toàn bằng MoonBit, dựa trên đường ống dùng chung và lớp truyền tải, hỗ trợ mục tiêu Wasm-GC cho Native và Cloudflare Workers `cloudflare:sockets`.

Hỗ trợ xác thực SCRAM-SHA-256 / MD5 / văn bản thuần, nâng cấp Direct TLS và StartTLS, yêu cầu đường ống đồng thời, giao dịch tự động hoàn tác độc quyền với `with_tx`, bộ đệm câu lệnh biên dịch trước có dung lượng cố định dựa trên `@lru.Lru`, hợp nhất biên dịch trước khi bộ đệm không khớp trong một lượt đi-về, kênh thông báo bất đồng bộ `LISTEN` / `NOTIFY`, kết nối pool có giới hạn (`Pool`), cũng như chuyển dự phòng và kết nối bù trừ giữa nhiều nút ngang hàng (`PeerClient` và `ReadOnly`).

## Ví dụ sử dụng

Nhập vào `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Kết nối PostgreSQL đơn máy qua chuỗi kết nối và thực hiện truy vấn, giao dịch đồng thời:

```moonbit
// Xây dựng cấu hình qua URI và tự động quản lý đóng bằng with_client
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Tái sử dụng đường ống đồng thời và tận dụng bộ đệm biên dịch trước trên cùng một kết nối
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Giao dịch độc quyền: khi hàm ném lỗi hoặc gặp hủy bất đồng bộ, gửi ROLLBACK qua protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Bật định tuyến sẵn sàng cao và thử lại chế độ chỉ đọc cho nhiều nút PostgreSQL ngang hàng:

```moonbit
// Hỗ trợ phân tích chuỗi kết nối đa nút phân tách bằng dấu phẩy và kết nối bù trừ
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() bao bọc giao diện Executor, chuyển dự phòng và thử lại an toàn khi đường truyền bị ngắt
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Truy vấn ghi không tự động phát lại khi bị ngắt kết nối
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Thiết kế tối ưu hóa hiệu năng

- Hợp nhất vi lô batch song công đầy đủ cho `Pipeline` dùng chung của [conn](https://github.com/anydb-run/api/tree/main/conn) (`auto_pipeline` bật mặc định, có thể điều chỉnh hoặc tắt qua `auto_pipeline` và `auto_pipeline_limit`): các yêu cầu đồng thời trên cùng một kết nối được lập lịch và hợp nhất thành vi lô batch để gửi đi; phản hồi được sắp xếp lại theo thứ tự trong coroutine đọc Leader-Follower
- Hủy truy vấn ngoài luồng và khả năng quan sát: `Client` ghi nhận `BackendKeyData` trong giai đoạn bắt tay, có thể gửi `CancelRequest` qua `cancel_query()` để hủy truy vấn chậm phía máy chủ; hỗ trợ hủy theo định thời bằng `cancel_on_timeout` và hook `on_query` ghi lại thời gian thực thi SQL
- Nhập xuất luồng `COPY`: hỗ trợ ghi hàng loạt bằng `copy_in` và xuất theo từng khung hình qua callback bằng `copy_out` thông qua kênh độc quyền, kết hợp với kết nối pool có giới hạn `Pool` để cô lập các giao dịch đồng thời
- Bộ đệm câu lệnh biên dịch trước `@lru.Lru`, giải mã cột kết quả nhị phân và loại bỏ trùng lặp trong một lượt đi: các SQL cùng cấu trúc được phân mảnh theo OID tham số để lưu handle biên dịch trước; khi tạo bảng lần đầu và đưa vào bộ đệm, `result_formats` được tính trước dựa trên `@pg_proto.supports_binary_result`; khi khớp bộ đệm, các cột có khả năng giải mã nhị phân gốc sẽ yêu cầu định dạng kết quả nhị phân, trong khi `type_map` tùy chỉnh hoặc cột ngày giờ vẫn giữ định dạng văn bản; khi khởi động lạnh đồng thời với cùng SQL, các yêu cầu biên dịch trước được hợp nhất qua `@rt.Waiter`; khi loại bỏ khỏi bộ đệm, các thông điệp `Close(S)` được hợp nhất vào một lượt đi-về duy nhất cho câu lệnh mới
- Bảo vệ trạng thái giao dịch: ngăn việc gửi các lệnh `BEGIN`, `COMMIT`, `ROLLBACK` trần bên ngoài `with_tx`; khi xảy ra ngoại lệ bên trong `with_tx` hoặc bị hủy bởi `@rt.race` từ bên ngoài, gửi lại `ROLLBACK` trong vùng không thể hủy

## Mô tả giao diện

### Cấu hình và máy khách đơn lẻ

- `Config::from_url(url)`: phân tích chuỗi kết nối `postgres://` / `postgresql://`, hỗ trợ `sslmode` (`prefer` / `allow` thiết lập `tls_optional`, khi máy chủ từ chối TLS thì hạ cấp về kết nối không mã hóa; `require` / `verify-*` yêu cầu TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` và `auto_pipeline`; `Config` ngoài ra còn hỗ trợ cấu hình `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` và `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: cấu trúc thông báo bất đồng bộ, bao gồm `pid`, `channel`, `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: bể kết nối bất đồng bộ có giới hạn dựa trên semaphore, hỗ trợ `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` và triển khai `Executor`
- `Executor`、`Tx`、`QueryResult`、`Row`: Bên triển khai `Executor` chỉ cần cung cấp `query` và `simple_query`, còn `query_one` và `exec` có triển khai mặc định dựa trên `query`

### Client ngang hàng có khả năng sẵn sàng cao và các loại lỗi

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: Tái sử dụng mẫu cấu hình một nút thông qua `node : Config`, kết hợp với tập hợp các nút ngang hàng cùng tham số lùi dần và bù trừ để [peer](https://github.com/anydb-run/api/tree/main/peer) điều phối
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Triển khai `Executor` cho định tuyến chỉ đọc và cung cấp `query_scalar`, dùng để logic kho dữ liệu chuyển sang nút phụ ngang hàng hoặc cùng một thực thể chủ
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`, cung cấp phương thức `is_transport()` và `message()`

Chi tiết mã hóa/giải mã giao thức lớp dưới xem tại [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Kiểm thử bằng container cục bộ

Thư mục này chứa môi trường kiểm thử PostgreSQL SCRAM-SHA-256 hai nút, xem tại [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Đặt `ANYDB_LIVE_DOCKER=1` rồi chạy `moon test --target native pg` để thực hiện kiểm thử tích hợp đầu cuối với cơ sở dữ liệu thật.
