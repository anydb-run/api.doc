# color

Biblioteca de conversión de espazo de cor BT.601 e interpolación bic-lineal de crominancia para codificación e descodificación de imaxes, que activa, segundo o backend, ARMv8 NEON e x86_64 AVX2 / AVX-512 (distribución en tempo de execución Native), Wasm SIMD128 e táboas LUT sen ramas (Wasm-GC / JS), cunha saída de bits idéntica en todos os obxectivos.

Inclúe a conversión de RGB8 / RGBA8 a YUV420 aliñado a bloques macro (`rgb_to_yuv420`, `rgba_to_yuv420`), a interpolación bic-lineal de crominancia en fotograma completo e liña a liña para restaurar RGB8 / RGBA8 desde YUV420 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), así como ferramentas de recorte por saturación e cálculo da luminancia.

## Exemplo de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Codificar unha imaxe RGB8 en planos YUV420 e despois interpolala para restaurala como RGBA8:

```moonbit
// Preparar a entrada RGB8 e os planos de saída Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Converter RGB8 e encher os planos YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Usar interpolación bic-lineal de crominancia para restaurar píxeis RGBA8 (Alpha enchido con 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Descrición da interface

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: recorte de saturación enteiro a `[0, 255]`, así como o cálculo da luminancia studio-swing BT.601 dun píxel
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: conversión de RGB8 / RGBA8 compacto ou con paso a planos Y/U/V con recheo nas bordas de bloques macro
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: interpolación bic-lineal de crominancia YUV420 de fotograma completo a RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: interpolación bic-lineal de crominancia liña a liña en modo fluxo co contexto de crominancia superior e inferior para restaurar RGB8 / RGBA8

## Avaliación do rendemento

${ ./bench.md }

O código fonte da avaliación e os scripts de graficación están en [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
