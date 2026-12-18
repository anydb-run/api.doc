# color

A library for BT.601 color space conversion and bilinear chroma upsampling in image codecs, enabling ARMv8 NEON and x86_64 AVX2 / AVX-512 (Native runtime dispatch), Wasm SIMD128, and zero-branch LUT lookup (Wasm-GC / JS) per backend, with bit-identical output across all targets.

Includes RGB8 / RGBA8 to macroblock-aligned YUV420 conversion (`rgb_to_yuv420`, `rgba_to_yuv420`), full-frame and per-row bilinear chroma upsampling to reconstruct RGB8 / RGBA8 from YUV420 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), plus saturation-clamping and luma-computation utilities.

## Usage

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Encode an RGB8 image into YUV420 planes, then upscale back to RGBA8:

```moonbit
// Prepare RGB8 input and Y/U/V output planes
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Convert RGB8 and fill the YUV420 planes
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Reconstruct RGBA8 pixels via bilinear chroma upsampling (Alpha set to 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## API

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: integer saturation clamping to `[0, 255]`, and single-pixel BT.601 studio-swing luma computation
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: tight or strided RGB8 / RGBA8 to Y/U/V planes with macroblock edge padding
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: Full-frame YUV420 bilinear chroma upsampling to RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: per-row streaming upsampling with upper and lower chroma context to reconstruct RGB8 / RGBA8

## Benchmarks

${ ./bench.md }

See [color/bench](https://github.com/anydb-run/api/tree/main/color/bench) for the evaluation source code and plotting scripts.
