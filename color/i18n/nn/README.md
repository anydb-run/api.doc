# color

Bibliotek for BT.601-fargeomforming og bilineær kromatisering for biletkoding og -dekoding, med ARMv8 NEON og x86_64 AVX2 / AVX-512 aktiverte separat i backenden (distribuert ved Native-køretid), Wasm SIMD128 og greiningsfri LUT-søking (Wasm-GC / JS), der alle mål leverer same bitdjupn.

Inkluderer omforming frå RGB8 / RGBA8 til makroblokkjustert YUV420 (`rgb_to_yuv420`, `rgba_to_yuv420`), bilineær kromatisering og gjenoppretting frå heile YUV420-rammer og rad for rad til RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), i tillegg til verktøy for mettingsavgrensing og lysstyrkeutrekning.

## Brukardøme

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Kod ein RGB8-bilete til YUV420-plan, og gjenopprett deretter med kromatisering til RGBA8:

```moonbit
// Gjer klar RGB8-inndata og Y/U/V-utdataplan
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Omform RGB8 og fyll YUV420-plan
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Gjenopprett RGBA8-pikslar med bilineær kromatisering (Alpha fylt med 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Grensesnittskildring

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: Heltalsavgrensing til `[0, 255]` og utrekning av BT.601 studio-swing-lysstyrke for éin piksel
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: Kompakt eller stegbasert omforming frå RGB8 / RGBA8 til Y/U/V-plan med utfylling ved makroblokkantar
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: Bilineær kromatisering av heile YUV420-rammer til RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: Strøymessig gjenoppretting av RGB8 / RGBA8 med radvis kromatisering som tek omsyn til kromatisk kontekst over og under

## Prestasjonsvurdering

${ ./bench.md }

Vurderingskjeldekoden og teikneskrifta finn du i [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
