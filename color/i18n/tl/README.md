# color

Library para sa pag-encode at pag-decode ng imahe sa paglipat ng espasyo ng kulay na BT.601 at bilinear chroma upsampling; naka-enable sa bawat backend na ARMv8 NEON at x86_64 AVX2 / AVX-512 (runtime dispatch ng Native), Wasm SIMD128 at zero-branch LUT lookup (Wasm-GC / JS), na may pare-parehong output ng bit sa bawat target.

Kasama ang paglipat ng RGB8 / RGBA8 patungo sa macroblock-aligned na YUV420 (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420 na buong frame at per-row na bilinear chroma upsampling upang ibalik ang RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), at mga utility para sa saturated clamping at pagkuha ng luminance.

## Sample ng Paggamit

I-import sa `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

I-encode ang RGB8 na imahe patungo sa YUV420 plane, tapos i-upsample upang ibalik sa RGBA8:

```moonbit
// Ihanda ang RGB8 na input at mga output plane ng Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// I-convert ang RGB8 at i-fill ang YUV420 plane
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Gumamit ng bilinear chroma upsampling upang ibalik ang RGBA8 na pixel (punan ang Alpha ng 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Paliwanag ng Interface

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: integer na saturated clamping patungo sa `[0, 255]`, at single-pixel na BT.601 studio-swing luminance calculation
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: compact o may stride na RGB8 / RGBA8 patungo sa macroblock edge-padded na Y/U/V plane
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: buong frame na YUV420 bilinear chroma upsampling patungo sa RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: per-row na gumagamit ng upper at lower chroma context na streaming upsampling upang ibalik ang RGB8 / RGBA8

## Pagsusuri ng Performance

${ ./bench.md }

Ang source code ng pagsusuri at script para sa plotting ay makikita sa [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
