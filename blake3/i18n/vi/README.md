# blake3

Thư viện băm mật mã học BLAKE3 và xác minh cây con Merkle theo khối, giao diện và hành vi tương thích với đặc tả [b3_tree](https://github.com/u220/b3_tree) của Rust.

Hỗ trợ băm một lần, tóm tắt tăng dần theo luồng, đầu ra mở rộng độ dài tùy ý XOF, xác thực thông điệp bằng khóa, tạo khóa từ ngữ cảnh, callback băm con cho mỗi khối và hợp nhất khối theo luồng (`Merger`). Khi biên dịch cho mục tiêu Native, thư viện phân phối các phần mở rộng C tận dụng ARMv8 NEON và x86_64 AVX-512F+BW / AVX2 tại thời điểm chạy; khi biên dịch cho mục tiêu Wasm, thư viện kích hoạt nén song song SIMD128; khi chạy trên mục tiêu Wasm-GC và JS, thư viện sử dụng triển khai vô hướng với thanh ghi, không cấp phát bộ nhớ.

## Ví dụ sử dụng

Nhập vào trong `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

Tính toán tóm tắt chuẩn, băm có khóa và hợp nhất tăng dần theo khối:

```moonbit
// Băm một lần tiêu chuẩn và băm theo lát cắt
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// Xác thực có khóa và suy sinh khóa từ ngữ cảnh
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// Xuất băm con của mỗi khối trong một lần, dùng để tiếp tục truyền và xác minh theo khối
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// Tính toán độc lập băm con của một khối dữ liệu tại vị trí lệch, sau đó hợp nhất theo thứ tự để khôi phục băm gốc
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

Băm tăng dần theo luồng, callback băm con cho mỗi khối và hợp nhất gốc theo luồng:

```moonbit
// Ghi luồng tiêu chuẩn và mở rộng đầu ra (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// Ghi theo luồng và kích hoạt callback băm con tại ranh giới khối
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// Sử dụng bộ hợp nhất luồng để đẩy các băm con theo thứ tự nhằm khôi phục băm gốc
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## Giải thích giao diện

### Tóm tắt cơ bản và chế độ có khóa

- `empty_hash()`: trả về tóm tắt BLAKE3 chuẩn tương ứng với đầu vào trống
- `hash(data)`: tính toán tóm tắt chuẩn của `BytesView`
- `hash_xof(data, out_len)`: Tạo tóm tắt đầu ra mở rộng với độ dài byte được chỉ định
- `keyed_hash(key, data)`: sử dụng khóa để tính toán BLAKE3-MAC
- `derive_key(context, key_material)`: tạo khóa dựa trên chuỗi ngữ cảnh tách biệt miền
- `hash_uint64_block(m0, ..., m15, block_len)`: thực hiện nén không cấp phát cho một khối đã được nạp vào các thanh ghi thông điệp và trả về 64 bit số nguyên đầu tiên theo thứ tự little-endian

### Cây con theo khối và hợp nhất song song

- `hash_with(data, on_block, block_size?)`: duyệt qua dữ liệu theo kích thước khối là lũy thừa của 2, xuất ra `(offset, block_len, sub_hash)` cho mỗi khối và trả về băm gốc
- `hash_blocks(data, block_size?)`: trả về một bộ `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: tính toán độc lập băm con của một khối dữ liệu được căn chỉnh tại `offset` (đặt `is_only = true` khi tổng độ dài không lớn hơn một khối)
- `merge_root(hashes)`: hợp nhất một lần các băm con của từng khối đã được sắp xếp để khôi phục tóm tắt gốc
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, dùng để hợp nhất tăng dần các băm con theo luồng

### Tính toán tăng dần theo luồng và các hằng số

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: tạo các loại bộ băm luồng
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: thêm dữ liệu `BytesView` theo từng phần, trích xuất tóm tắt hoặc đặt lại trạng thái
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: các hằng số độ dài chuẩn
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, cung cấp phương thức `message()`

## Đánh giá hiệu năng

${ ./bench.md }

Mã nguồn đánh giá và tập lệnh vẽ biểu đồ có tại [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
