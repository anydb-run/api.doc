# color

BT.601-kleurruimte-omskakelings- en bilineêre chroma-opmonstersamplingsbibliotheek vir beeldkodeer- en -ontkodering; skakel per agterkant ARMv8 NEON en x86_64 AVX2 / AVX-512 (Native-tydsuitdeling), Wasm SIMD128 en takvrye LUT-tabelopslag (Wasm-GC / JS) in; bit-identiese uitvoer vir elke teiken.

Sluit RGB8 / RGBA8-na-makro-blok-gelykgestelde YUV420-omskakeling (`rgb_to_yuv420`, `rgba_to_yuv420`), volledige- en per-ry bilineêre chroma-opmonstersampling ter herstel van YUV420 na RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), asook versadigingstoevoer- en helderheidsberekeningshulpmiddels in.

## Gebruiksvoorbeeld

Voer in `moon.pkg` in:

```moonbit
import {
  "anydb/api/color",
}
```

Kodeer 'n RGB8-beeld na YUV420-vlakke en herstel dit deur opmonstersampling na RGBA8:

```moonbit
// Berei RGB8-invoer en Y/U/V-uitsetvlakke voor
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Skakel RGB8 om en vul die YUV420-vlakke
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Herstel RGBA8-piksels met bilineêre chroma-opmonstersampling (Alpha word met 0xFF gevul)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Oortrekkingsverduideliking

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: Heeltalversadigingstoevoer na `[0, 255]`, asook BT.601-studio-swing-helderheidsberekening per piksel
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: Kompakte of met stapgrootte voorsiene RGB8 / RGBA8-na-Y/U/V-vlakomskakeling met makro-blokrandvulling
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: Bilineêre chroma-opmonstersampling van 'n volledige YUV420-raam na RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: Stroomgebaseerde opmonstersampling per ry met boonste en onderste chroma-konteks ter herstel van RGB8 / RGBA8

## Prestasie-evaluering

${ ./bench.md }

Die evaluering-bronkode en grafiekskripsie is beskikbaar by [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
