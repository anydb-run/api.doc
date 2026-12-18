# color

Pustaka penukaran ruang warna BT.601 dan pensampelan naik krominans dwilinear untuk pengekodan dan penyahkodan imej, dengan ARMv8 NEON dan x86_64 AVX2 / AVX-512 (disediakan semasa masa jalan Native), Wasm SIMD128 serta carian jadual LUT tanpa cabang (Wasm-GC / JS) diaktifkan secara berasingan mengikut bahagian belakang, dan semua sasaran menghasilkan output bit yang konsisten.

Termasuk penukaran RGB8 / RGBA8 kepada YUV420 yang dijajarkan dengan blok makro (`rgb_to_yuv420`, `rgba_to_yuv420`), pemulihan RGB8 / RGBA8 melalui pensampelan naik krominans dwilinear bagi bingkai penuh dan setiap baris YUV420 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), serta alat pemotongan tepu dan pengiraan kecerahan.

## Contoh penggunaan

Masukkan dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Kodkan imej RGB8 kepada satah YUV420, kemudian lakukan pensampelan naik untuk memulihkannya kepada RGBA8:

```moonbit
// Sediakan input RGB8 dan satah output Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Tukar RGB8 dan isikan satah YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Pulihkan piksel RGBA8 menggunakan pensampelan naik krominans dwilinear (Alpha diisi dengan 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Penerangan antara muka

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: pemotongan tepu integer kepada `[0, 255]`, serta pengiraan kecerahan BT.601 studio-swing bagi satu piksel
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: penukaran RGB8 / RGBA8 yang padat atau dengan langkah kepada satah Y/U/V yang diisi di pinggir blok makro
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: pensampelan naik krominans dwilinear bagi keseluruhan bingkai YUV420 kepada RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: pemulihan RGB8 / RGBA8 melalui pensampelan naik secara strim mengikut baris dengan menggabungkan konteks krominans atas dan bawah

## Penilaian prestasi

${ ./bench.md }

Kod sumber penilaian dan skrip lukisan boleh didapati di [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
