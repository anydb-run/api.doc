# color

BT.601 spalvų erdvės konvertavimo ir bikartinio chromatiškumo didinimo vaizdų kodavimo/dekodavimo biblioteka, kurioje pagal backendą atskirai įgalinami ARMv8 NEON ir x86_64 AVX2 / AVX-512 (Native vykdomosios aplinkos skirstymas), Wasm SIMD128 bei nulinio šakojimo LUT lentelių paieška (Wasm-GC / JS); visų taikinių išvestis bitiškai identiška.

Apima RGB8 / RGBA8 konvertavimą į makroblokui pritaikytą YUV420 (`rgb_to_yuv420`, `rgba_to_yuv420`), viso kadro ir eilutinis bikartinis chromatiškumo didinimas, atkuriant RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), taip pat prisotinimo apribojimo ir ryškumo skaičiavimo įrankius.

## Naudojimo pavyzdys

Įtraukti `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 vaizdą konvertuoti į YUV420 plokštumas, tada bikartiniu chromatiškumo didinimu atkurti į RGBA8:

```moonbit
// Paruošti RGB8 įvestį ir Y/U/V išvesties plokštumas
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Konvertuoti RGB8 ir užpildyti YUV420 plokštumas
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Bikartiniu chromatiškumo didinimu atkurti RGBA8 pikselius (Alpha užpildoma 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Sąsajos aprašymas

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: sveikojo tipo prisotinimo apribojimas `[0, 255]` ir vieno pikselio BT.601 studijinio diapazono ryškumo skaičiavimas
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: kompaktiškas arba su žingsniu RGB8 / RGBA8 konvertavimas į makrobloko kraštus papildytas Y/U/V plokštumas
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: viso kadro YUV420 bikartinis chromatiškumo didinimas, konvertuojamas į RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: eilutinis srautinis atkūrimas į RGB8 / RGBA8, naudojant viršutinės ir apatinės eilutės chromatiškumo kontekstą

## Našumo vertinimas

${ ./bench.md }

Vertinimo šaltinis ir grafiko kūrimo skriptas: [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
