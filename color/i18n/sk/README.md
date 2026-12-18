# color

Knihovna na konverziu farebného priestoru BT.601 a bilineárne vzorkovanie chrominancie pri kódovaní a dekódovaní obrazu; podľa backendu aktivuje ARMv8 NEON a x86_64 AVX2 / AVX-512 (natívna distribúcia v čase spustenia), Wasm SIMD128 a vyhľadávanie v tabuľke LUT bez vetvenia (Wasm-GC / JS); všetky ciele poskytujú rovnaký bitový výstup.

Zahŕňa prevod RGB8 / RGBA8 na makroblokovo zarovnané YUV420 (`rgb_to_yuv420`, `rgba_to_yuv420`), obnovu RGB8 / RGBA8 z celého rámca YUV420 a bilineárne vzorkovanie chrominancie po riadkoch (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`) ako aj nástroje na sýtosné orezanie a výpočet jasu.

## Príklad použitia

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Kódujte obraz RGB8 do rovín YUV420 a následne ho obnovte vzorkovaním do RGBA8:

```moonbit
// Pripravte vstup RGB8 a výstupné roviny Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Konvertujte RGB8 a vyplňte roviny YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Obnovte pixely RGBA8 bilineárnym vzorkovaním chrominancie (Alpha sa doplní na 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Popis rozhrania

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: celočíselné sýtosné orezanie na `[0, 255]` a výpočet jasu jedného pixelu podľa BT.601 so štúdiovým rozsahom (studio-swing)
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: kompaktný alebo so krokom (stride) prevod RGB8 / RGBA8 do rovín Y/U/V s doplnením na okrajoch makroblokov
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: bilineárne vzorkovanie chrominancie celého rámca YUV420 na RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: riadok po riadku prúdové vzorkovanie s využitím kontextu chrominancie z horného a dolného riadka pre obnovu RGB8 / RGBA8

## Hodnotenie výkonu

${ ./bench.md }

Zdrojový kód na hodnotenie a skripty na vykresľovanie nájdete v [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
