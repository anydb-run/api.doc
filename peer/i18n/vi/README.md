# peer

Thư viện quản lý kết nối đa peer có tính sẵn sàng cao, cung cấp lựa chọn chính sách cân bằng tải, hồi phục giảm dần theo hàm mũ, tái kết nối hợp nhất khi chỉ còn một peer, thiết lập kết nối đối xung xen kẽ và chuyển đổi dự phòng an toàn lũy đẳng.

Phù hợp với các kịch bản có nhiều node PostgreSQL, Valkey hoặc bất kỳ node máy chủ không trạng thái nào, tách rời việc quản lý kết nối khỏi chính sách an toàn cho đọc và ghi: chỉ khi bên gọi ghi rõ thao tác là lũy đẳng (`retry=true`) và nguyên nhân thất bại là ngắt kết nối ở tầng truyền tải, thư viện mới thực hiện tái kết nối và thử lại, tránh việc các lệnh ghi bị phát lại một cách âm thầm.

## Ví dụ sử dụng

Nhập vào trong `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Cấu hình danh sách đa peer, chính sách luân phiên có trọng số trơn và độ trễ đối xung xen kẽ:

```moonbit
// Phân tích chuỗi peer (khi không chỉ định cổng rõ ràng sẽ dùng default_port)
let p1 = @peer.Peer::parse("10.0.0.1:6379", default_port=6379, weight=2)
let p2 = @peer.Peer::parse("10.0.0.2", default_port=6379, weight=1)

let conf = @peer.PeerConfig(
  [p1, p2],
  balance=@peer.Balance::RoundRobin,
  hedge_ms=50,
)
let mgr = @peer.PeerManager::connect(
  conf,
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  peer => open_backend(peer),
)
defer mgr.close()

// Chỉ các thao tác chỉ đọc hoặc lũy đẳng mới bật retry=true, cho phép chuyển sang peer tiếp theo để thử lại sau khi mất kết nối
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Thuật toán và hiệu năng

- Cân bằng tải: `Order` hỗ trợ đường dẫn nhanh bỏ qua việc sắp xếp khi các peer có trọng số bằng nhau và không có node đang trong thời gian hồi phục; `RoundRobin` thực hiện luân phiên có trọng số trơn và đường dẫn nhanh hằng số cho từng node, phân tán đều lưu lượng có trọng số cao theo các cấp ưu tiên; `Random` lấy mẫu dựa trên tổng tích lũy của các trọng số khác không
- Hồi phục giảm dần theo hàm mũ: đối với các peer thất bại liên tiếp, hệ thống sẽ tránh chúng bằng thời gian hồi phục tăng gấp đôi, giới hạn trên được xác định bởi `max_cooldown_ms`, và số lần hồi phục sẽ được đặt lại sau khi tái kết nối thành công
- Thiết lập kết nối đối xung xen kẽ: khi `hedge_ms` là số dương, nếu cuộc gọi chính vượt ngưỡng đối xung mà vẫn chưa thiết lập được kết nối, hệ thống sẽ kích hoạt trước các node dự phòng để cạnh tranh thiết lập kết nối; node thành công đầu tiên sẽ tiếp quản kết nối và hủy bỏ nhánh chậm hơn
- Tái kết nối đơn lẻ đồng thời: tái sử dụng [singleflight](https://github.com/anydb-run/api/tree/main/singleflight), khi nhiều coroutine cùng kích hoạt tái kết nối do mất kết nối, chúng sẽ tự động được hợp nhất thành một lần thiết lập kết nối duy nhất

## Mô tả giao diện

### Phân tích node và chính sách lựa chọn

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: định nghĩa và phân tích hàng loạt các node peer, hỗ trợ định dạng IPv4, tên miền và `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Thiết lập kết nối đối xung và trình quản lý kết nối

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: tập hợp peer cùng các cấu hình về hồi phục và đối xung
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: khởi tạo các cuộc gọi theo thứ tự được chọn từ `PeerSet` hoặc thực hiện đối xung đồng thời
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, cung cấp phương thức `message()`

## Kiểm thử bằng container cục bộ

Có thể sử dụng cấu hình container trong thư mục để mô phỏng việc node bị sập và chuyển đổi theo thời gian thực, xem [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
