# color

Librería de conversión de espacio de color BT.601 y remuestreo de croma por interpolación bilineal para codificación y descodificación de imágenes; habilita por backend ARMv8 NEON y x86_64 AVX2 / AVX-512 (despacho en tiempo de ejecución nativo), Wasm SIMD128 y búsqueda LUT sin ramificación (Wasm-GC / JS), con salida bit a bit idéntica en todos los destinos.

Incluye la conversión de RGB8 / RGBA8 a YUV420 alineado a macrobloques (`rgb_to_yuv420`, `rgba_to_yuv420`), el remuestreo de croma por interpolación bilineal de YUV420 a RGB8 / RGBA8 por frame completo y por línea (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), así como herramientas de truncamiento por saturación y cálculo de luminancia.

## Ejemplo de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Codificar una imagen RGB8 a planos YUV420 y luego remuestrearla para restaurarla como RGBA8:

```moonbit
// Preparar la entrada RGB8 y los planos de salida Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Convertir RGB8 y rellenar los planos YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Restaurar los píxeles RGBA8 mediante remuestreo de croma por interpolación bilineal (Alpha rellenado con 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Descripción de la API

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: truncamiento saturado entero a `[0, 255]` y cálculo de luminancia BT.601 studio-swing por píxel
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: RGB8 / RGBA8 compacto o con paso a planos Y/U/V de YUV420 con relleno en el borde del macrobloque
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: remuestreo de croma por interpolación bilineal de YUV420 de frame completo a RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: remuestreo en flujo por línea combinando el contexto de croma superior e inferior para restaurar RGB8 / RGBA8

## Evaluación de rendimiento

${ ./bench.md }

Véase el código fuente de las evaluaciones y los guiones de graficación en [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
