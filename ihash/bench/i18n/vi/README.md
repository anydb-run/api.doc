# ihash/bench

Bộ công cụ chuẩn đo hiệu năng cho băm tốc độ cao phi mật mã và tạo luồng khóa, so sánh thông lượng giữa [ihash](https://github.com/anydb-run/api/tree/main/ihash) với `Hasher` của thư viện chuẩn MoonBit và bản tham chiếu Rust.

## Cách chạy

Chạy bài chuẩn đo hiệu năng release trên Native hoặc Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Chạy nhóm đối chứng Rust và đánh giá tổng hợp đa mục tiêu MoonBit:

```bash
bun ./ihash/bench/script/run.js
```

Xem trước hoặc tạo biểu đồ SVG so sánh, cũng như chạy phân tích hiệu năng:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Các hạng mục đánh giá

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: so sánh thông lượng băm của `@ihash.hash64` và `Hasher` của thư viện chuẩn ở các độ dài đầu vào khác nhau
- `stream_1m`: thông lượng của `@ihash.Stream::fill` khi liên tục tạo 1 MiB luồng khóa giả ngẫu nhiên
