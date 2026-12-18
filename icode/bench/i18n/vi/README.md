# icode/bench

Bộ kiểm thử chuẩn hiệu năng (benchmark) chuỗi hóa MoonBit, so sánh hiệu năng và kích thước của `icode`, `moonbitlang/protobuf` và thư viện chuẩn `@json` trên cùng một nhóm bộ dữ liệu.

## Bộ dữ liệu kiểm thử

- `log`: 10.000 nhật ký truy cập có cấu trúc
- `mesh`: 25.000 lưới đỉnh hình tam giác 3D
- `minecraft_savedata`: 500 tệp lưu game người chơi lồng nhau sâu
- `mk48`: 1.000 khung cập nhật thực thể và địa hình thời gian thực

## Chạy đánh giá

Chạy benchmark bản release lần lượt trên Native và Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Chạy toàn bộ kiểm tra vòng tròn mã hóa/giải mã và kiểm thử khói `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Phân tích hiệu năng và tạo biểu đồ

Thu thập mẫu hotspot từ Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Xuất mã trung gian Wasm-GC dạng văn bản (WAT) để phân tích inlining và kiểm tra biên:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Xem trước cục bộ hoặc tải lên biểu đồ SVG so sánh ba thư viện và cập nhật tài liệu đánh giá:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
