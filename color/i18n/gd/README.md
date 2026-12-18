# color

Leabharlann airson tionndadh fànais datha BT.601 agus samplaidh croma bilinear ann an co-còdadh ìomhaigh, le ARMv8 NEON agus x86_64 AVX2 / AVX-512 (sgaoileadh-rithist Native), Wasm SIMD128 agus lorg LUT gun bheag (Wasm-GC / JS) air an cumadh a rèir a chùl-taighe, le toradh bit-thuas co-thaiceil air gach targaid.

Tha e a' toirt a-steach tionndadh RGB8 / RGBA8 gu YUV420 co-chruith ri mhac-bhloc (`rgb_to_yuv420`, `rgba_to_yuv420`), samplaidh croma bilinear air an YUV420 frèam-làmh is ri linne airson a thilleadh gu RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), cuideachd uisgean sàtairidh a' gheàrradh le tionalc solais.

## Earràis chleachdadh

Cuir a-steach san `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Tha an ìomhaigh RGB8 air a còdadh gu plàin YUV420, an uair sin air a sampladh a-nas àirde air ais gu RGBA8:

```moonbit
// ullachadh ionnsaigh RGB8 agus plàin toradh Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// tionndadh RGB8 agus lìonadh plàin YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// sampladh croma bilinear airson phicsealan RGBA8 a thilleadh (lìonadh Alpha le 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Mìneachadh eadar-aghaidh

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: gearradh sàtairidh slàn-aire gu `[0, 255]`, agus tionalc solais aon phicseal BT.601 studio-swing
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: tionndadh RGB8 / RGBA8 dùmhlachd no le ceum gu plàin Y/U/V co-chruith ri mhac-bhloc le lìonadh oir
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: sampladh croma bilinear air frèam-làmh YUV420 gu RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: sampladh croma sreap ri linne le co-theacsa croma àrda is ìosal airson RGB8 / RGBA8 a thilleadh

## Luachadh coileanaidh

${ ./bench.md }

Faigh co-fhoinsrach an luachaidh agus sgeulaidhean plotaidh ann an [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
