# heap

Thư viện heap nhị phân tối thiểu tổng quát và heap tối thiểu có chỉ mục được triển khai hoàn toàn bằng MoonBit, không phụ thuộc bên ngoài, đồng thời hỗ trợ các mục tiêu Native, Wasm-GC, Wasm và JS.

`MinHeap` cung cấp hàng đợi ưu tiên nhẹ và thuật toán Floyd xây dựng heap trong thời gian tuyến tính; `IndexedHeap` hỗ trợ xóa và cập nhật ưu tiên của bất kỳ phần tử nào trong thời gian logarit thông qua `Handle` có kiểm tra thế hệ và kỷ nguyên, phù hợp cho việc lập lịch bộ hẹn giờ bất đồng bộ và loại bỏ các kết nối nhàn rỗi.

## Ví dụ sử dụng

Nhập vào trong `moon.pkg`:

```moonbit
import {
  "anydb/api/heap",
}
```

Sử dụng heap tối thiểu thông thường và heap tối thiểu có chỉ mục có thể xóa và sửa đổi linh hoạt:

```moonbit
// Xây dựng heap tại chỗ trong thời gian tuyến tính và pop phần tử nhỏ nhất
let min_heap = @heap.MinHeap::from_array([30, 10, 20])
let top = min_heap.pop()

// Sử dụng IndexedHeap để quản lý các handle tác vụ có thể hủy hoặc điều chỉnh ưu tiên bất cứ lúc nào
let idx_heap : @heap.IndexedHeap[Int] = @heap.IndexedHeap()
let h1 = idx_heap.push(50)
let h2 = idx_heap.push(15)
let _ = idx_heap.update(h1, 5)
let _ = idx_heap.remove(h2)
let next = idx_heap.pop()
let _ = (top, next)
```

## Thiết kế và tính năng

- Lọc xuống và lọc lên sử dụng phương pháp di chuyển lỗ trống, giảm số lần ghi lại mảng sau mỗi lần hoán đổi.
- `IndexedHeap` tái sử dụng bộ nhớ bên trong thông qua ngăn xếp các ô trống, đồng thời xóa ngay tham chiếu khi phần tử bị xóa để GC thu hồi.
- `Handle` mang theo thế hệ của ô và kỷ nguyên xóa, tránh thao tác sai trên các mục mới được ghi vào handle đã bị xóa hoặc đã được làm trống.

## Mô tả giao diện

### Heap tối thiểu tổng quát

- `MinHeap(capacity?)` / `MinHeap::by(less, capacity?)`: tạo heap trống theo `Compare` hoặc bộ so sánh tùy chỉnh.
- `MinHeap::from_array(items)` / `MinHeap::from_array_by(items, less)`: xây dựng heap trong thời gian tuyến tính.
- `push(val)` / `pop()` / `peek()` / `replace_top(val)` / `length()` / `is_empty()` / `clear()`: các thao tác push, pop và thay thế đỉnh heap bằng một lần lọc xuống.

### Heap tối thiểu có chỉ mục

- `IndexedHeap(capacity?)` / `IndexedHeap::by(less, capacity?)`: tạo heap tối thiểu có chỉ mục.
- `push(val)`: chèn phần tử và trả về `Handle` không rõ ràng có thể dùng để định vị.
- `pop()` / `peek()` / `get(handle)` / `contains(handle)`: truy vấn hoặc pop mục nhỏ nhất.
- `remove(handle)` / `update(handle, val)`: xóa hoặc cập nhật nút theo handle trong thời gian logarit và sắp xếp lại heap; trả về `None` khi handle không còn hợp lệ.
- `length()` / `is_empty()` / `clear()`: truy vấn số lượng và làm trống, đặt lại (khiến các handle cũ không còn hợp lệ).

Xem mã nguồn và bài kiểm tra tại [heap](https://github.com/anydb-run/api/tree/main/heap).
