# color

Biblioteca de conversió d'espai cromàtic BT.601 i interpolació bilineal de chroma per a codificació i descodificació d'imatges. Segons el backend, s'activen ARMv8 NEON i x86_64 AVX2 / AVX-512 (distribució en temps d'execució nativa), Wasm SIMD128 i consultes LUT sense branques (Wasm-GC / JS); totes les sortides són idèntiques bit a bit.

Inclou la conversió de RGB8 / RGBA8 a YUV420 alineat per macroblocs (`rgb_to_yuv420`, `rgba_to_yuv420`), la reconstrucció de RGB8 / RGBA8 a partir de YUV420 mitjançant interpolació bilineal de chroma per a fotograma complet i processament per fileres (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), així com eines de truncament per saturació i càlcul de lluminositat.

## Exemples d'ús

S'importa a `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Codifica una imatge RGB8 a plans YUV420 i la reconstrueix a RGBA8 mitjançant interpolació:

```moonbit
// Preparar la entrada RGB8 i els plans de sortida Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Convertir RGB8 i omplir els plans YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Reconstruir els píxels RGBA8 mitjançant interpolació bilineal de chroma (alpha omplert amb 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Descripció de la interfície

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: truncament per saturació d'enters a `[0, 255]`, i càlcul de lluminositat BT.601 studio-swing per a un sol píxel
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: conversió de RGB8 / RGBA8 compactes o amb pas a plans Y/U/V amb reompliment als marges dels macroblocs
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: interpolació bilineal de chroma de YUV420 a nivell de fotograma complet cap a RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: interpolació per fileres amb context de chroma superior i inferior, reconstrucció en flux de RGB8 / RGBA8

## Avaluació de rendiment

${ ./bench.md }

El codi font de les proves i els scripts de gràfics es troben a [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
