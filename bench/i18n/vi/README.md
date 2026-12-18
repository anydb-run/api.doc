# bench

Thư viện hỗ trợ đo vi chuẩn hiệu năng dùng chung giữa các sub-package, cung cấp bộ đếm thời gian trung vị thích ứng, trình xây dựng dữ liệu kiểm thử xác định và công cụ định dạng chỉ số JSON, hỗ trợ các mục tiêu Native, Wasm, Wasm-GC và JS.

## Ví dụ sử dụng

Import vào `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Sử dụng bộ đếm thời gian trung vị thích ứng để đo thời gian tiêu thụ của nhân đồng bộ và bất đồng bộ, sau đó xuất ra các chỉ số có cấu trúc thống nhất:

```moonbit
// Chuẩn bị lát cắt đầu vào xác định và thực hiện đo vi chuẩn thích ứng
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Xuất chỉ số JSON theo định dạng thông lượng byte
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Mô tả giao diện

### Đếm thời gian trung vị thích ứng

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: hiệu chỉnh số lần lặp thông qua một lần khởi tạo nóng hoặc ngân sách thời gian, rồi trả về `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: đo thời gian tiêu thụ trung vị theo micro giây cho mỗi vòng của khối lượng công việc bất đồng bộ

### Dữ liệu xác định và chỉ số JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: tạo chuỗi byte giả ngẫu nhiên có thể tái hiện giữa các bài kiểm tra vi chuẩn
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: xây dựng đối tượng JSON kết quả kiểm tra vi chuẩn tiêu chuẩn

Mã nguồn và bài kiểm tra xem tại [bench](https://atomgit.com/anydb/api/tree/main/bench).
