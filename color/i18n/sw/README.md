# color

Kiraka cha mabadiliko ya anga la rangi BT.601 na kupanua sampuli ya kromatiki kwa mstari-mwili kwa ajili ya enconding na decoding ya picha; kwa kila backend huwasha ARMv8 NEON na x86_64 AVX2 / AVX-512 (usambazaji wa runtime ya Native), Wasm SIMD128 na utafutaji LUT usio na magawanyiko (Wasm-GC / JS), matokeo ya biti ya kila lengo ni ya kufanana.

Inajumuisha mabadiliko ya RGB8 / RGBA8 ku YUV420 kwa kukusanywa kwa bloku kubwa (`rgb_to_yuv420`, `rgba_to_yuv420`), kupanua sampuli ya kromatiki kwa mstari-mwili kwa fremu nzima na kwa mstari kwa mstari ili kurejesha RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), pamoja na zana za kukata kwa ukomo na uhesabu wa mng'uo.

## Mfano wa Matumizi

Kuingiza kwenye `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Kubadilisha picha ya RGB8 kuwa ndege za YUV420, kisha kupanua kurejesha RGBA8:

```moonbit
// Tenga ingizo la RGB8 na ndege za Y/U/V za matokeo
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Badilisha RGB8 na kujaza ndege za YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Tumia kupanua sampuli ya kromatiki kwa mstari-mwili kurejesha pikseli za RGBA8 (Alpha imejazwa 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Maelezo ya Kifungo

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: kukata kwa nambari kamili hadi ukomo wa `[0, 255]`, na uhesabu wa mng'uo wa pikseli moja ya BT.601 studio-swing
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: kubadilisha RGB8 / RGBA8 imara au zenye hatua ku ndege za Y/U/V zenye kujaza ncha ya bloku kubwa
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: kupanua sampuli ya kromatiki kwa mstari-mwili kwa fremu nzima ya YUV420 kurejesha RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: kila mstari ikiunganisha muktadha wa juu na chini wa kromatiki, kupanua kwa mtiririko kurejesha RGB8 / RGBA8

## Kadirio la Utendaji

${ ./bench.md }

Chanzo cha kadirio na skripti ya mchoro zipo [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
