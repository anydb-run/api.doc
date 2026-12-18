# color

Pildikodeerimise ja -dekodeerimise jaoks mõeldud BT.601 värviruumi teisendamise ning bilineaarse kromaatilise ülesmõõtmise teek, mis toetub tagaosaga vastavalt ARMv8 NEON-ile ja x86_64 AVX2 / AVX-512-ile (Native käitusaegne jaotamine), Wasm SIMD128-ile ja nullhargenduseta LUT-otsingule (Wasm-GC / JS); kõikide sihtmärkide väljundid on bittide tasemel identsed.

Sisaldab RGB8 / RGBA8 teisendamist makroplokkidega joondatud YUV420-ks (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420 täiskaadri ja ridade kaupa bilineaarse kromaatilise ülesmõõtmise kaudu RGB8 / RGBA8 taastamist (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`) ning küllastumislõikamise ja heleduse arvutamise tööriistu.

## Kasutusnäited

Lisa `moon.pkg`-i:

```moonbit
import {
  "anydb/api/color",
}
```

Kodeeri RGB8 pilt YUV420 tasandiks, taasta see seejärel ülesmõõtmisega RGBA8-ks:

```moonbit
// Valmista ette RGB8 sisend ja Y/U/V väljundtasandid
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Teisenda RGB8 ja täida YUV420 tasandid
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Taasta RGBA8 pikslid bilineaarse kromaatilise ülesmõõtmisega (Alpha täidetakse väärtusega 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Liidese kirjeldus

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: täisarvulise väärtuse küllastumislõikamine vahemikku `[0, 255]` ning ühe pikseli BT.601 stuudio-swing heleduse arvutamine
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: kompaktne või sammuga RGB8 / RGBA8 teisendamine makroplokkide servadega täidetud Y/U/V tasanditeks
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: terve kaadri YUV420 bilineaarne kromaatiline ülesmõõtmine RGB8 / RGBA8-ks
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: ridade kaupa ülemise ja alammise kromaatilise kontekstiga vooguline ülesmõõtmine, taastades RGB8 / RGBA8

## Jõudluse hindamine

${ ./bench.md }

Hindamise lähtekood ja jooniste skriptid leiate aadressil [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
