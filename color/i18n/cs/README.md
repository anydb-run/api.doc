# color

Knihovna pro převod do barevného prostoru BT.601 a bilineární chromatickou interpolaci (up-sampling), orientovaná na kódování a dekódování obrazů. Podle backendu zvlášť povoleny ARMv8 NEON a x86_64 AVX2 / AVX-512 (nativní runtime dispatch), Wasm SIMD128 a bezprohřívkové LUT dotazování (Wasm-GC / JS); výstup všech cílů je bitově identický.

Obsahuje převod RGB8 / RGBA8 na makroblokem zarovnaný YUV420 (`rgb_to_yuv420`, `rgba_to_yuv420`), plnofremovou a řádkovou bilineární chromatickou interpolaci (up-sampling) YUV420 zpět na RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), stejně jako nástroje pro saturační omezení a výpočet jasu.

## Příklad použití

Zařazení v `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Kódování RGB8 obrazu do rovinného YUV420 a následná interpolace (up-sampling) zpět do RGBA8:

```moonbit
// Příprava RGB8 vstupu a výstupních rovin Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Převod RGB8 a zaplnění rovin YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Bilineární chromatická interpolace (up-sampling) pro obnovení RGBA8 pixelů (Alpha vyplněno 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Popis rozhraní

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: celočíselné saturační omezení do rozsahu `[0, 255]` a výpočet jasu jednoho pixele podle BT.601 studio-swing
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: těsně uložený nebo s krokem RGB8 / RGBA8 na makroblokově okrajově doplněné roviny Y/U/V
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: plnofremová bilineární chromatická interpolace (up-sampling) YUV420 na RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: řádková streamovaná interpolace (up-sampling) s kontextem horní a spodní chromatické roviny pro obnovení RGB8 / RGBA8

## Výkonnostní testy

${ ./bench.md }

Zdrojový kód testů a skripty pro vykreslování grafů najdete v [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
