# color

Biblioteca de conversão de espaço de cor BT.601 e supersampling de crominância bilinear para codificação/decodificação de imagens, com ativação por backend: ARMv8 NEON e x86_64 AVX2 / AVX-512 (dispatch em tempo de execução nativo), Wasm SIMD128 e consulta LUT sem ramificação (Wasm-GC / JS), com saída bit a bit consistente em todos os alvos.

Inclui conversão de RGB8 / RGBA8 para YUV420 alinhada a macroblocos (`rgb_to_yuv420`, `rgba_to_yuv420`), supersampling de crominância bilinear YUV420 em quadro completo e por linha para reconstrução de RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), bem como ferramentas de truncamento saturado e cálculo de luminância.

## Exemplo de uso

Importe em `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Codifique uma imagem RGB8 para planos YUV420 e reconstrua em RGBA8 por supersampling:

```moonbit
// Preparar a entrada RGB8 e os planos de saída Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Converter RGB8 e preencher os planos YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Usar supersampling de crominância bilinear para reconstruir pixels RGBA8 (Alpha preenchido com 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Descrição da interface

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: truncamento saturado de inteiros para `[0, 255]` e cálculo de luminância BT.601 studio-swing por pixel
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: conversão de RGB8 / RGBA8 contíguo ou com passo (stride) para planos Y/U/V com preenchimento de borda de macrobloco
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: supersampling de crominância bilinear YUV420 em quadro completo para RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: supersampling por linha em streaming, com contexto de crominância superior e inferior, para reconstruir RGB8 / RGBA8

## Benchmarks de desempenho

${ ./bench.md }

O código-fonte dos benchmarks e os scripts de plotagem estão disponíveis em [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
