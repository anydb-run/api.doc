# color

Llyfrgell trosi gofod lliw BT.601 a uwchraddon lliw-dwedd ddeulinglog ar gyfer codio/adicodio delweddau; mae'n galluogi ARMv8 NEON neu x86_64 AVX2 / AVX-512 (darganfod amryngodol gweithrediad), Wasm SIMD128 neu chwiliad LUT heb gangiadau (Wasm-GC / JS), gyda allbwn bit cyson ar draws pob targed.

Mae'n cynnwys troi RGB8 / RGBA8 i YUV420 aledig bloc mawr (`rgb_to_yuv420`, `rgba_to_yuv420`), uwch samplu chroma bilineraidd ffram lawn a rhodd-wych i adfer RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), a offer tori sychrwydd a chyfrifo disgleirdeb.

## Enghraifft ddefnw

Amgoddi mewn `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Codio delwedd RGB8 i blannau YUV420, yna uwch samplu i adfer RGBA8:

```moonbit
// Paratoi mewnfa RGB8 a phlannau allbwn Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Trosi RGB8 a llenwi plannau YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Defnyddio uwch samplu chroma bilineraidd i adfer pixeiliau RGBA8 (llenwi Alpha â 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Manylebion y rhyngwyneb

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: Tori sychrwydd cyfanrif i `[0, 255]`, a chyfrifiad disgleirdeb BT.601 studio-swing picsel sengl
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: Troi RGB8 / RGBA8 dwys neu â stryd i blannau Y/U/V wedi'u llenwi ar ymylon bloc mawr
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: Troi YUV420 ffram lawn drwy uwch samplu chroma bilineraidd i RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: Uwch samplu llwyth rhodd-wych sy'n cysylltu cyd-destun chroma uchaf a isaf i adfer RGB8 / RGBA8

## Gwerthusiad perfformiad

${ ./bench.md }

Gweler y cod ffynhonnell profi a'r sgriptiau plotio yn [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
