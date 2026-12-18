# color

Pustaka konversi ruang warna BT.601 dan upsampling krominansi bilinear untuk pengodean-pengodean ulang gambar, dengan backend yang masing-masing mengaktifkan ARMv8 NEON dan x86_64 AVX2 / AVX-512 (distribusi saat runtime Native), Wasm SIMD128 serta LUT pencarian tabel tanpa percabangan (Wasm-GC / JS), dengan output bit yang konsisten di semua target.

Mencakup konversi RGB8 / RGBA8 ke YUV420 yang selaras blok makro (`rgb_to_yuv420`, `rgba_to_yuv420`), pemulihan RGB8 / RGBA8 melalui upsampling krominansi bilinear pada frame penuh dan per baris dari YUV420 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), serta alat pemotongan saturasi dan perhitungan kecerahan.

## Contoh penggunaan

Impor di `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Kodekan gambar RGB8 menjadi format planar YUV420, lalu lakukan upsampling untuk memulihkannya menjadi RGBA8:

```moonbit
// Siapkan input RGB8 dan planar output Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Konversi RGB8 dan isi planar YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Pulihkan piksel RGBA8 menggunakan upsampling krominansi bilinear (Alpha diisi dengan 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Deskripsi antarmuka

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: pemotongan saturasi integer ke `[0, 255]`, serta perhitungan kecerahan BT.601 studio-swing per piksel
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: konversi RGB8 / RGBA8 padat atau dengan stride ke planar Y/U/V dengan padding tepi blok makro
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: konversi seluruh frame YUV420 ke RGB8 / RGBA8 melalui upsampling krominansi bilinear
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: pemulihan RGB8 / RGBA8 melalui upsampling streaming per baris dengan menggabungkan konteks krominansi atas dan bawah

## Penilaian kinerja

${ ./bench.md }

Kode sumber penilaian dan skrip pembuatan grafik dapat dilihat di [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
