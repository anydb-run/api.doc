# buf/bench

Bộ công cụ đo chuẩn hiệu năng cao cho bộ đệm byte và quét không sao chép, so sánh [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` và `ReadBuf`) với thư viện chuẩn `@buffer.Buffer`, `BytesView` và các triển khai phân tích vô hướng。

## Cách chạy

Chạy đo chuẩn release dưới Native hoặc Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Chạy qua script đo chuẩn và xuất biểu đồ so sánh hoặc phân tích điểm nóng:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Các hạng mục đánh giá

- `push_u32_le_4k` / `push_u64_le_4k`: Ghi hàng loạt số nguyên không dấu 32 bit và 64 bit theo thứ tự little-endian
- `push_bytes_64k` / `push_utf8_4k`: Nối thêm lát cắt byte khối lớn và ghi mã hóa chuỗi ASCII/UTF-8
- `frame_mux_4k`: Ghi đa hợp gói nhị phân nhiều khung với điền lại độ dài (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: Quét nhanh một byte (`\n`) và ký tự xuống dòng (`\r\n`) bằng `ReadBuf`
- `parse_i64_64x18`: Phân tích hàng loạt số nguyên thập phân ASCII bằng `ReadBuf::parse_ascii_int64`
