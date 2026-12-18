# color/bench

Bộ công cụ đo hiệu năng chuyển đổi không gian màu RGB/RGBA và YUV420, đo thông lượng mã hóa và giải mã của [color](https://github.com/anydb-run/api/tree/main/color), đồng thời so sánh với bản tham chiếu C gốc của `libwebp`.

## Cách chạy

Chạy bộ đo hiệu năng MoonBit ở chế độ Native hoặc Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Biên dịch và chạy chương trình tham chiếu C của `libwebp`, sau đó thực hiện bộ đo so sánh MoonBit:

```bash
bun ./color/bench/script/run.js
```

Xem trước hoặc tạo biểu đồ SVG so sánh, cũng như chạy phân tích hiệu năng:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Các hạng mục đánh giá

- `rgb_to_yuv_512`: Mã hóa chuyển đổi RGB24 sang YUV420 phẳng ở độ phân giải trung bình (512×384)
- `rgba_to_yuv_1080p`: Mã hóa chuyển đổi RGBA32 sang YUV420 phẳng ở độ phân giải Full HD (1920×1080)
- `yuv_to_rgb_512`: Khôi phục chuyển đổi YUV420 sang RGB24 ở độ phân giải trung bình (512×384)
- `yuv_to_rgba_1080p`: Khôi phục chuyển đổi YUV420 sang RGBA32 ở độ phân giải Full HD (1920×1080)
