# color

Bibliothèque de conversion d'espace colorimétrique BT.601 et de suréchantillonnage chroma bilinéaire destinée à la codification/décodification d'images, activant selon le backend respectivement ARMv8 NEON et x86_64 AVX2 / AVX-512 (dispatch runtime Native), Wasm SIMD128 et recherche LUT sans branche (Wasm-GC / JS), avec une sortie bit-exacte sur chaque cible.

Inclut la conversion de RGB8 / RGBA8 en YUV420 aligné sur macroblocs (`rgb_to_yuv420`, `rgba_to_yuv420`), le suréchantillonnage chroma bilinéaire de YUV420 (frame complète et ligne par ligne) pour restituer du RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), ainsi que des utilitaires de troncature par saturation et de calcul de luminance.

## Exemple d'utilisation

Pour l'intégrer dans `moon.pkg` :

```moonbit
import {
  "anydb/api/color",
}
```

Encoder une image RGB8 en plans YUV420, puis la restituer en RGBA8 par suréchantillonnage :

```moonbit
// Préparation des plans d'entrée RGB8 et de sortie Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Conversion RGB8 et remplissage des plans YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Restitution des pixels RGBA8 par suréchantillonnage chroma bilinéaire (Alpha rempli avec 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Description de l'interface

- `clamp_byte(v)` / `rgb_to_y(r, g, b)` : troncature par saturation en entier dans `[0, 255]`, et calcul de luminance BT.601 studio-swing pour un pixel unique
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)` : conversion de RGB8 / RGBA8 (compact ou avec pas) en plans Y/U/V avec remplissage de bords de macrobloc
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)` : suréchantillonnage chroma bilinéaire de la frame complète YUV420 vers RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)` : suréchantillonnage chroma par ligne combinant le contexte chroma haut/bas, en streaming, pour restituer du RGB8 / RGBA8

## Évaluation des performances

${ ./bench.md }

Le code source des benchmarks et les scripts de génération graphique se trouvent dans [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
