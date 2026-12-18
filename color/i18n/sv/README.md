# color

Ett bibliotek för BT.601-färgomvandling och bilineär krominansamplning, avsett för bildkoderings- och -avkodning, som per backend aktiverar respektive ARMv8 NEON och x86_64 AVX2 / AVX-512 (native körtidsspridning), Wasm SIMD128 samt grenfri LUT-uppslagning (Wasm-GC / JS). Alla mål ger bitexakt likadan utdata.

Innehåller konvertering av RGB8 / RGBA8 till makroblockjusterad YUV420 (`rgb_to_yuv420`, `rgba_to_yuv420`), bilineär krominansamplning av YUV420 (hel ram respektive radvis) för återställning till RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), samt verktyg för mättnadsavskärning och ljusstyrkeberäkning.

## Användningsexempel

Importera i `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Koda en RGB8-bild till YUV420-plan och sampla sedan upp för att återställa till RGBA8:

```moonbit
// Förbered RGB8-indata samt Y/U/V-utdataplan
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Konvertera RGB8 och fyll i YUV420-planen
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Återställ RGBA8-pixlar med bilineär krominansamplning (alpha fylls med 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Gränssnittsbeskrivning

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: Heltalsmättnadsavskärning till `[0, 255]` samt ljusstyrkeberäkning enligt BT.601 studio-swing för en enskild pixel
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: Kompakt eller stegad RGB8 / RGBA8 konverterad till Y/U/V-plan med fyllnad vid makroblockens kanter
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: Bilineär krominansamplning av hel YUV420-ram konverterad till RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: Radvis strömsamplning med krominankontext från ovan och nedan för att återställa RGB8 / RGBA8

## Prestandautvärdering

${ ./bench.md }

Källkoden samt skripten för utvärdering och grafik finns i [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
