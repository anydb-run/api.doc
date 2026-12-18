# lru

Thư viện cache LRU generic hiệu năng cao được triển khai hoàn toàn bằng MoonBit, hỗ trợ cả mục tiêu Native và Wasm-GC.

Sử dụng thiết kế mảng chỉ mục tĩnh kết hợp chỉ mục danh sách liên kết hai chiều và danh sách liên kết thu hồi vị trí trống; sau khi khởi tạo nóng, thao tác đọc, ghi và loại bỏ đều hoàn tất trong thời gian hằng số trung bình mà không cần cấp phát đối tượng nút thường xuyên; khi mục bị loại bỏ, xóa hoặc thu nhỏ dung lượng, tự động xóa tham chiếu khóa-giá trị để GC kịp thời thu hồi.

## Ví dụ sử dụng

Nhập vào trong `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Tạo cache dung lượng cố định, truy vấn trúng tăng thứ tự, và đặt trước vị trí trống để loại bỏ:

```moonbit
// Tạo cache có giới hạn dung lượng và ghi các cặp khóa-giá trị
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// Truy vấn trúng sẽ đưa mục đến đầu danh sách vừa sử dụng, còn peek giữ nguyên thứ tự
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Trước khi ghi mục mới, có thể loại bỏ trước mục lâu không dùng nhất để gộp chi phí dọn dẹp bên ngoài
let pre_evict = cache.evict_if_full()
```

## Thiết kế và hiệu năng

- Lớp dưới dùng chỉ mục số nguyên thay con trỏ heap để duy trì danh sách liên kết hai chiều, giảm áp lực quét GC và tăng tính cục bộ cache
- Danh sách liên kết vị trí trống kết hợp chỉ mục `Map[K, Int]`, giúp `get`, `put` và `remove` đều có độ phức tạp thời gian hằng số
- Cung cấp `evict_if_full()` và `pop_lru()`, cho phép lớp trên (như cache câu lệnh đã biên dịch trước của PostgreSQL) đồng thời gộp thông điệp đóng câu lệnh vào cùng một lượt đi-về mạng khi xảy ra loại bỏ
- Hỗ trợ điều chỉnh dung lượng linh hoạt tại thời điểm chạy (`resize`) và chế độ vô hiệu hóa dung lượng bằng không

## Mô tả giao diện

### Khởi tạo và truy vấn dung lượng

- `Lru(capacity)`: Tạo cache theo số mục tối đa; dung lượng không dương sẽ tự động vô hiệu hóa hành vi cache
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: Truy vấn hoặc thu nhỏ dung lượng linh hoạt; khi vượt giới hạn, trả về danh sách mục bị loại bỏ theo thứ tự LRU

### Thao tác đọc, ghi và loại bỏ

- `get(key)` / `peek(key)` / `contains(key)`: Tìm kiếm mục; chỉ `get` mới cập nhật thứ tự vừa sử dụng
- `peek_mru()` / `peek_lru()`: Xem mục đầu và cuối mà không thay đổi thứ tự
- `iter()`: Duyệt các cặp khóa-giá trị theo thứ tự từ vừa sử dụng gần đây đến lâu không sử dụng nhất
- `put(key, val)` / `get_or_insert(key, init)`: Ghi hoặc khởi tạo trì hoãn; khi đầy, trả về cặp khóa-giá trị cũ bị loại bỏ
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: Loại bỏ chính xác, xóa một mục riêng lẻ hoặc đặt lại bộ lưu trữ bên trong

Xem mã nguồn và bài kiểm tra tại [lru](https://atomgit.com/anydb/api/tree/main/lru).
