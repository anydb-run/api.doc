# color

ພື້ນຖານສຳລັບການແປງ space ຂອງ BT.601 ແລະ bilinear chroma upsampling ເພື່ອ image codec, ຕັ້ງໃຊ້ ແຕ່ລະ backend: ARMv8 NEON ແລະ x86_64 AVX2 / AVX-512 (Native runtime dispatch), Wasm SIMD128 ແລະ zero-branch LUT lookup (Wasm-GC / JS), ຜົນລັບຂອງແຕ່ລະ target ແມ່ນ bit-identical.

ປະກອບມີ RGB8 / RGBA8 ແປງເປັນ YUV420 ທີ່ macro-block aligned (`rgb_to_yuv420`, `rgba_to_yuv420`), full-frame ແລະ row-by-row bilinear chroma upsampling ກັບຄືນ RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), ຈະລັບ saturation clamping ແລະ luma computation utilities.

## ຕົວຢ່າງການນຳໃຊ້

ນຳເຂົ້າໃນ `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

ເອົາຮູບພາບ RGB8 ແປງເປັນ YUV420 planes, ກັບ upsampling ກັບຄືນເປັນ RGBA8:

```moonbit
// ຕຽບໃຫ້ RGB8 input ແລະ Y/U/V output planes
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// ແປງ RGB8 ແລະ ກ້ອນຄຸມ YUV420 planes
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// ໃຊ້ bilinear chroma upsampling ກັບຄືນ RGBA8 pixels (Alpha ກ້ອນຄຸມເປັນ 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## ຄຳອະທິບາຍ interface

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: integer saturation clamping ເຖິງ `[0, 255]`, ແລະ luma computation ຂອງ pixel ເດັ່ງດຽວ BT.601 studio-swing
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: packed ຫຼື ນຳ step ເຮັບ RGB8 / RGBA8 ແປງເປັນ Y/U/V planes ທີ່ macro-block edge padded
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: full-frame YUV420 bilinear chroma upsampling ແປງເປັນ RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: row-by-row ເຊື່ອມຕໍ່ chroma context ຢູ່ເທິງ ແລະ ລຸ່ມ, streaming upsampling ກັບຄືນ RGB8 / RGBA8

## ການທົດລອງປະສິດທິພາບ

${ ./bench.md }

benchmark ສີບໍ່ແລະ script ເຂົ້າເບິ່ງ [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
