# color

Bibliotek for BT.601-fargesoneomregning og bilineær kromaoppstempling for bildekoding, der ARMv8 NEON og x86_64 AVX2 / AVX-512 (Native kjørstidstidspasning) aktiveres for Native, mens Wasm SIMD128 og grenefri LUT-oppslaging (Wasm-GC / JS) aktiveres for Wasm. Bitidentisk output for alle mål.

Inneholder konvertering fra RGB8 / RGBA8 til makroblokkjustert YUV420 (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420 heilbilde- og radbasert bilineær kromaoppstempling for gjenopprettelse av RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), samt verktøy for metningsskjær og lysintensitetsberegning.

## Brukseksempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Kode et RGB8-bilde til YUV420-plan og oppstemple deretter for å gjenopprette RGBA8:

```moonbit
// Forbered RGB8-inngang og Y/U/V-utgangsplan
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Konverter RGB8 og fyll YUV420-planene
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Bruk bilineær kromaoppstempling for å gjenopprette RGBA8-piksler (Alpha fylles med 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Grensesnittbeskrivelse

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: Heltallsmetningsskjær til `[0, 255]`, samt per-pikkel BT.601 studio-swing lysintensitetsberegning
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: Kompakt eller stegbasert RGB8 / RGBA8 til makroblokkekantpadde Y/U/V-plan
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`：Bilineær kromitasampleoppskalering av hele YUV420-rammen til RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`：Linjeforlinje strømbasert kromitasampleoppskalering med tilstøtende kontekst for å rekonstruere RGB8 / RGBA8

## Prestandavurdering

${ ./bench.md }

Se kildekoden for prestanda og plottingskriptet i [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
