# lb

Thư viện các thuật toán cân bằng tải và backoff lũy tiến được triển khai thuần MoonBit, không có phụ thuộc bên ngoài, đồng thời hỗ trợ các nền tảng đích Native, Wasm-GC, Wasm và JS.

Tách các thuật toán round-robin trọng số mượt, xáo trộn ngẫu nhiên đồng xác suất và có trọng số, cùng backoff lũy tiến bị cắt cụt có jitter; không gắn với đồng hồ hệ thống hoặc nguồn ngẫu nhiên, thuận tiện cho kiểm thử đơn vị tất định và tái sử dụng đa nền tảng.

## Ví dụ sử dụng

Khai báo trong `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Cấu hình backoff lũy tiến và bộ lập lịch round-robin trọng số mượt:

```moonbit
// Tính độ trễ kết nối lại ở lần thử thứ attempt, giới hạn ở mức tối đa và áp dụng chiến lược jitter
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Tạo bộ lập lịch round-robin trọng số mượt theo trọng số
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Tính toán tại chỗ thứ tự chuyển đổi dự phòng cho lát cắt các nút ứng viên
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Thuật toán và tính năng

- Khi tất cả các nút có trọng số bằng nhau, `Swrr` sử dụng nhánh xử lý nhanh round-robin bằng con trỏ với thời gian hằng số; khi trọng số không bằng nhau, nó duy trì phân phối mượt, tránh tình trạng các nút có trọng số cao được chọn liên tiếp thành cụm
- `Swrr::order_subset`, `uniform_shuffle` và `weighted_shuffle` đều hỗ trợ sắp xếp lại tại chỗ dựa trên khoảng chỉ mục, không cấp phát thêm lát cắt nào
- `Backoff::delay_ms` dùng phép toán bit để cắt cụt theo giới hạn trên và phép tính `Int64` để tránh tràn phép dịch bit, hỗ trợ các chế độ jitter `None`, `Full` và `Equal`

## Mô tả API

### Backoff lũy tiến bị cắt cụt

- `Jitter`: kiểu liệt kê các chế độ jitter (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: tạo cấu hình và tính thời gian backoff tính bằng mili giây

### Round-robin trọng số mượt và xáo trộn

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: tạo và đặt lại trạng thái lập lịch
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: chọn nút tiếp theo hoặc sắp xếp thứ tự ưu tiên cho lát cắt các nút ứng viên
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: xáo trộn đồng trọng số và xáo trộn có trọng số, đều không hoàn lại

### Kiểu lỗi

- `LbError`: bao gồm `InvalidBackoff` và `InvalidWeights`, cung cấp phương thức `message()`

Xem mã nguồn và bài kiểm thử tại [lb](https://github.com/anydb-run/api/tree/main/lb).
