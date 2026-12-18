# blake3/bench

Bộ công cụ đo hiệu năng băm mật mã và hợp nhất cây con theo khối BLAKE3, đo thông lượng đa mục tiêu và so sánh với `blake3` Rust chính thức cùng `b3_tree`.

Thư viện cốt lõi nằm tại [blake3](https://github.com/anydb-run/api/tree/main/blake3), công cụ đo chuẩn chung xem tại [bench](https://github.com/anydb-run/api/tree/main/bench).

## Cách chạy

Chạy đo chuẩn release dưới Native hoặc Wasm-GC (xuất chỉ số JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Chạy nhóm đối chứng Rust và đánh giá tổng hợp đa mục tiêu MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Xem trước cục bộ hoặc tạo biểu đồ SVG so sánh, cũng như chạy lấy mẫu điểm nóng và phân tích WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Các hạng mục đánh giá

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: thông lượng tóm tắt một lần của `@blake3.hash` ở các quy mô đầu vào khác nhau
- `hash_blocks_4m`: thời gian `@blake3.hash_blocks` mất để xuất toàn bộ băm khối con trên khối dữ liệu lớn
- `merge_root`: thời gian `@blake3.merge_root` mất để thực hiện hợp nhất cây Merkle trên mảng tóm tắt khối con
