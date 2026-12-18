# color

Leabharlann chun spás dath BT.601 a thiontú agus sampláil uachtaigh dhélineach chróim a dhéanamh do chódú agus díchódú íomhánna; cuirtear i bhfeidhm ARMv8 NEON agus x86_64 AVX2 / AVX-512 (dáileadh ag am rite Native) de réir an chúlra, chomh maith le Wasm SIMD128 agus cuardach LUT gan bhrainse (Wasm-GC / JS), agus bíonn an aschur beartach comhionann do gach sprioc.

Cuimsíonn sé tiontú RGB8 / RGBA8 go YUV420 comhthreomhar le blúirí móra (`rgb_to_yuv420`, `rgba_to_yuv420`), athghiniúint RGB8 / RGBA8 trí shampláil uachtaigh dhélineach chróim a dhéanamh ar fhráma iomlán agus ar ghnáthshraith YUV420 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), chomh maith le huirlisí chun sáithiú a chur faoi chois agus soiléireacht a ríomh.

## Samplaí úsáide

I `moon.pkg`, cuir isteach:

```moonbit
import {
  "anydb/api/color",
}
```

Códáil íomhá RGB8 go plánaí YUV420, ansin déan sampláil uachtaigh chun í a athghiniúint mar RGBA8:

```moonbit
// Ullmhaigh ionchur RGB8 agus na plánaí aschuir Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Tiontaigh RGB8 agus líon na plánaí YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Athghinigh picteilíní RGBA8 trí shampláil uachtaigh dhélineach chróim a dhéanamh (Alpha líonta le 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Míniú ar na comhéadain

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: clamping sáithithe slánuimhreacha go `[0, 255]`, chomh maith le ríomh soiléireachta picteilín aonair de réir BT.601 studio-swing
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: tiontú dlúth nó le céim RGB8 / RGBA8 go plánaí Y/U/V le líonadh ar imeall an bhlúir mhóir
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: sampláil uachtaigh dhélineach chróim ar fhráma iomlán YUV420 chun RGB8 / RGBA8 a ghiniúint
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: athghiniúint sruthaithe RGB8 / RGBA8 de réir shraitheanna trí chomhthéacs cróim na sraitheanna thuas agus thíos a chur san áireamh le sampláil uachtaigh

## Meastóireacht ar fheidhmíocht

${ ./bench.md }

Tá an fhoinscode agus an script ghrafaithe le fáil in [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
