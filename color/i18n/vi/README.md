# color

Thư viện chuyển đổi không gian màu BT.601 và lấy mẫu tăng độ phân giải màu (chroma) song tuyến tính dành cho mã hóa/giải mã hình ảnh, kích hoạt theo backend lần lượt là ARMv8 NEON và x86_64 AVX2 / AVX-512 (phân phối runtime Native), Wasm SIMD128 và tra cứu bảng LUT không rẽ nhánh (Wasm-GC / JS), đầu ra của mọi target đều nhất bit.

Bao gồm chuyển đổi RGB8 / RGBA8 sang YUV420 căn chỉnh theo macroblock (`rgb_to_yuv420`, `rgba_to_yuv420`), lấy mẫu tăng độ phân giải màu song tuyến tính toàn khung và theo từng dòng từ YUV420 để khôi phục RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), cùng công cụ cắt ngưỡng bão hòa và tính toán độ sáng.

## Ví dụ sử dụng

Nhập trong `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Mã hóa hình ảnh RGB8 thành mặt phẳng YUV420, sau đó lấy mẫu tăng độ phân giải để khôi phục thành RGBA8:

```moonbit
// Chuẩn bị đầu vào RGB8 và mặt phẳng đầu ra Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Chuyển đổi RGB8 và điền vào mặt phẳng YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Khôi phục pixel RGBA8 bằng lấy mẫu tăng độ phân giải màu song tuyến tính (Alpha được điền 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Giải thích giao diện

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: cắt ngưỡng bão hòa số nguyên về `[0, 255]` và tính toán độ sáng BT.601 studio-swing cho một pixel
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: chuyển đổi RGB8 / RGBA8 dạng chặt hoặc có bước nhảy thành mặt phẳng Y/U/V được điền đệm ở cạnh macroblock
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: lấy mẫu tăng độ phân giải màu song tuyến tính toàn khung YUV420 để chuyển sang RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: khôi phục RGB8 / RGBA8 bằng lấy mẫu tăng độ phân giải theo dòng, kết hợp ngữ cảnh màu trên-dưới dạng luồng

## Đánh giá hiệu năng

${ ./bench.md }

Mã nguồn đánh giá và tập lệnh vẽ biểu đồ xem tại [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
