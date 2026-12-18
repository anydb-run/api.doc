# color

Biblioteko por BT.601-kolorspaca transformado kaj du-linia kromateca suprasamplado celanta bildan kodingon kaj dekodingon; laŭ la backendoj aktivigas respektive ARMv8 NEON kaj x86_64 AVX2 / AVX-512 (Native, distribuo ĉe funkciado), Wasm SIMD128 kaj senbranĉa LUT-ekstraro (Wasm-GC / JS); ĉiuj celoj produktas bit-samajn eligojn.

Inkluzivas konvertadon de RGB8 / RGBA8 al makrobloke alĝustigita YUV420 (`rgb_to_yuv420`, `rgba_to_yuv420`), kromatecan suprasampladon de plena kadro aŭ vico-post-vica el YUV420 por restarigi RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), kaj ilojn por saturada limigo kaj brilecokalkulado.

## Ekzemplo de uzo

Enkonduku en `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Kodu RGB8-bildon al YUV420-planoj, poste suprasampledu ĝin por restarigi RGBA8:

```moonbit
// Preparu la RGB8-enigon kaj la Y/U/V-elajn planojn
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Konvertu RGB8 kaj plenigu la YUV420-planon
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Restarigu RGBA8-pikselojn per du-linia kromateca suprasamplado (alfa plenigita per 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Interfaca priskribo

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: entjera saturada limigo al `[0, 255]`, kaj brilecokalkulado por unu pikselo laŭ BT.601 studio-swing
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: konvertado de kompaktaj aŭ paŝ-longaj RGB8 / RGBA8 al Y/U/V-planoj kun plenigo ĉe makroblokaj randoj
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: du-linia kromateca suprasamplado de la tuta kadro YUV420 por konverti al RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: vico-post-vica fluanta suprasamplado por restarigi RGB8 / RGBA8, uzante kromatajn kuntekstojn de la supra kaj malsupra vico

## Rendimentaj testoj

${ ./bench.md }

La testkodo kaj desegnaj skriptoj troviĝas ĉe [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
