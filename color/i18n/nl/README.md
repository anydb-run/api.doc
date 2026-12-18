# color

Bibliotheek voor BT.601-kleursruimteconversie en bilineaire chroma-upsample voor afbeeldingscodecs, met per backend ingeschakeld: ARMv8 NEON en x86_64 AVX2 / AVX-512 (native runtime dispatch), Wasm SIMD128 en branchvrije LUT-lookup (Wasm-GC / JS), met bit-identieke output voor alle doelen.

Bevat conversie van RGB8 / RGBA8 naar macroblock-gealigneerde YUV420 (`rgb_to_yuv420`, `rgba_to_yuv420`), full-frame en per-rij bilineaire chroma-upsample van YUV420 terughoudend RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), als ook verzadigingsafsnijding en helderheidsberekeningshulpmiddelen.

## Gebruiksvoorbeeld

Invoegen in `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8-afbeelding coderen naar YUV420-vlakken, dan upsamplen en terugbrengen naar RGBA8:

```moonbit
// RGB8-input en Y/U/V-uitvlakken voorbereiden
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 converteren en YUV420-vlakken vullen
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// RGBA8-pixels reconstrueren met bilineaire chroma-upsample (Alpha gevuld met 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Interfacespecificatie

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: integer verzadigingsafsnijding naar `[0, 255]`, en per-pixel BT.601 studio-swing helderheidsberekening
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: compacte of gestrapt RGB8 / RGBA8 conversie naar macroblock-randgevulde Y/U/V-vlakken
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: full-frame YUV420 bilineaire chroma-upsample naar RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: per-rij stroomopposite met boven/onder chroma-context voor reconstructie naar RGB8 / RGBA8

## Prestatietest

${ ./bench.md }

Zie [color/bench](https://github.com/anydb-run/api/tree/main/color/bench) voor de testbroncode en plotting-scripts.
