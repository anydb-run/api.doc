# color

Bibliotek til BT.601-farverumskonvertering og bilineær chroma-upsampling til billedkodning og -dekodning, der for hver backend aktiverer henholdsvis ARMv8 NEON og x86_64 AVX2 / AVX-512 (Native runtime-dispatch), Wasm SIMD128 samt grenfri LUT-opslag (Wasm-GC / JS), med identisk bitoutput på alle mål.

Omfatter konvertering af RGB8 / RGBA8 til makroblokjusteret YUV420 (`rgb_to_yuv420`, `rgba_to_yuv420`), gendannelse af RGB8 / RGBA8 via bilineær chroma-upsampling af hele YUV420-rammer og række for række (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`) samt værktøjer til mætningstrunkering og lysstyrkeberegning.

## Brugseksempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Kod et RGB8-billede til YUV420-planer, og gendan det derefter til RGBA8 via upsampling:

```moonbit
// Forbered RGB8-inddata og Y/U/V-uddataplaner
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Konvertér RGB8 og udfyld YUV420-planerne
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Gendan RGBA8-pixler med bilineær chroma-upsampling (Alpha udfyldes med 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Interfacebeskrivelse

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: Heltalsmætningstrunkering til `[0, 255]` samt lysstyrkeberegning for en enkelt pixel efter BT.601 studio-swing
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: Kompakt eller stride-baseret RGB8 / RGBA8 til Y/U/V-planer med udfyldning ved makroblokkanter
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: Bilineær chroma-upsampling af hele YUV420-rammer til RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: Strømbaseret upsampling række for række med chroma-kontekst fra rækken over og under til gendannelse af RGB8 / RGBA8

## Performanceevaluering

${ ./bench.md }

Evalueringskildekode og plotningsscript findes i [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
