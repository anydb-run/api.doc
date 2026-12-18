# ihash

Thư viện băm tốc độ cao, XOF và luồng khóa có thể nhảy tới dựa trên hàm vòng AES và gấp cây SIMD nhiều lớp, tương thích giao thức Rust [ihash](https://github.com/u220/ihash), đầu ra bit nhất quán trên mọi mục tiêu backend.

Mục tiêu Native sử dụng ARMv8 Crypto AES và x86_64 AVX-512 VAES / AES-NI (phân phối tại thời điểm chạy, fallback vô hướng tương thích bộ xử lý không có lệnh phần cứng), mục tiêu Wasm kích hoạt SIMD128 VPERM AES, mục tiêu Wasm-GC và JS chạy T-Table AES không cấp phát heap, cung cấp tóm tắt đa độ rộng, `Hasher` băm tăng dần và trình đọc luồng khóa `Stream` hỗ trợ `seek` / `fork`.

## Ví dụ sử dụng

Đưa vào trong `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

Tính toán tóm tắt đa độ rộng bit, ghi tăng dần và tạo luồng khóa xác định:

```moonbit
// Tính toán đồng thời tóm tắt 64 bit và 256 bit
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// Ghi tăng dần dạng luồng cho nhiều kiểu vô hướng và lát cắt byte
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// Tạo luồng khóa có thể định vị ngẫu nhiên (seek) và phân nhánh (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## Giải thích giao diện

### Tính toán tóm tắt

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: nhận `BytesView` không sao chép và tùy chọn chỉ định `seed`, tính toán tóm tắt little-endian với các độ rộng khác nhau
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: giao diện tóm tắt không sao chép dành cho `FixedArray[Byte]`

### Ghi tăng dần và luồng khóa

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## Đánh giá hiệu năng

${ ./bench.md }

Mã nguồn đánh giá và kịch bản vẽ biểu đồ xem tại [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
