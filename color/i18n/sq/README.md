# color

Libërë konvertimi të hapësirës ngjyrash BT.601 dhe zgjerimi binar të kromit për kodim/dekodim imazhesh; sipas backend-it aktivizohen ARMv8 NEON dhe x86_64 AVX2 / AVX-512 (shpërndarje kohë-ekzekutimi Native), Wasm SIMD128 dhe tabelim LUT pa degëzime (Wasm-GC / JS); dalje bit-gjithëmonë identike në çdo qëllim.

Përmban konvertim RGB8 / RGBA8 në YUV420 të alinuar me blloqe makro (`rgb_to_yuv420`, `rgba_to_yuv420`), zgjerim binar të kromit për YUV420 të plotë dhe rresht-pas-rreshti për rikthim në RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), si dhe mjetet e prerjes së ngopjes dhe llogaritjes së ndriçimit.

## Shembull përdorimi

Të importohet në `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Kodim imazhi RGB8 në plane YUV420, pastaj zgjerim binar për rikthim në RGBA8:

```moonbit
// Përgatitje e hyrjes RGB8 dhe planeve dalje Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Konvertim RGB8 dhe plotësim i planeve YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Zgjerim binar i kromit për rikthim pikselash RGBA8 (Alpha u mbush me 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Përshkrim i interfesit

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: prerje ngopjeje për numra të plotë në `[0, 255]` dhe llogaritje ndriçimi BT.601 studio-swing për piksel të vetëm
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: konvertim RGB8 / RGBA8 i ngushtë ose me hapësirë në plane Y/U/V YUV420 me plotësim te kufijtë e blloqeve makro
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: zgjerim binar i kromit për YUV420 të plotë, konvertim në RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: zgjerim binar i kromit rresht-pas-rreshti me kontekst kromatik sipër-poshtë, rikthim në RGB8 / RGBA8

## Vlerësim i performancës

${ ./bench.md }

Kodi burimor i vlerësimit dhe skriptet e vizualizimit shihni [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
