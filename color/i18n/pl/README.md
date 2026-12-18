# color

Biblioteka konwersji przestrzeni kolorów BT.601 i dwuliniowego upscalingu chrominacji do kodowania i dekodowania obrazów, z włączaniem per backend: ARMv8 NEON oraz x86_64 AVX2 / AVX-512 (dystrybucja w czasie natywnym), Wasm SIMD128 oraz bezgałęziowa tablica LUT (Wasm-GC / JS). Wyjście każdego celu jest zgodne bitowo.

Zawiera konwersję RGB8 / RGBA8 do YUV420 z wyrównaniem do makrobloków (`rgb_to_yuv420`, `rgba_to_yuv420`), pełno-ramkowy oraz wierszowy dwuliniowy upscaling chrominacji z YUV420 do RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), a także narzędzia do obcinania nasycenia i obliczania jasności.

## Przykład użycia

Import w pliku `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Kodowanie obrazu RGB8 do płaszczyzn YUV420, a następnie upscaling i przywrócenie do RGBA8:

```moonbit
// Przygotowanie wejścia RGB8 oraz płaszczyzn wyjściowych Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Konwersja RGB8 i wypełnienie płaszczyzn YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Dwuliniowy upscaling chrominacji do przywrócenia pikseli RGBA8 (Alpha wypełniony wartością 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Opis interfejsu

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: obcinanie wartości całkowitych do zakresu `[0, 255]` oraz obliczenie jasności pojedynczego piksela BT.601 studio-swing
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: zwarta lub z krokiem konwersja RGB8 / RGBA8 do płaszczyzn Y/U/V z wypełnieniem krawędzi makrobloku
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: pełno-ramkowy dwuliniowy upscaling chrominacji z YUV420 do RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: wierszowy strumieniowy upscaling z kontekstem chrominacji wiersza górnego i dolnego do przywrócenia RGB8 / RGBA8

## Benchmark wydajności

${ ./bench.md }

Źródło benchmarku i skrypty do generowania wykresów znajdziesz w [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
