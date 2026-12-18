# color

Şəkil kodlaşdırma/sıxma üçün BT.601 rəng məkanı çevrilməsi və bilinear xroma yüksəldirmə kitabxanası; arxalığa görə ARMv8 NEON və x86_64 AVX2 / AVX-512 (Native icratib yayılma), Wasm SIMD128 və sıfır budaqlı LUT cədvəl axtarışı (Wasm-GC / JS) aktivləşdirilir, bütün hədəflərdə çıxış bit uyğunluğu.

RGB8 / RGBA8-dən makrobloka uyğun YUV420-yə çevrilmə (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420-dən tam çərçivə və sətir-dən-sətirə bilinear xroma yüksəldirmə ilə RGB8 / RGBA8-ə bərpa (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), eləcə də saturasiya kəsilməsi və parlaqlıq hesablaması alətləri.

## İstifadə nümunəsi

`moon.pkg`-də import edin:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 şəklini YUV420 düzünə kodlaşdırın, sonra yüksəldirmə ilə RGBA8-ə bərpa edin:

```moonbit
// RGB8 girişi və Y/U/V çıxış düzülərini hazırlayın
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8-ü çevirin və YUV420 düzülərini doldurun
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Bilinear xroma yüksəldirmə ilə RGBA8 piksillərini bərpa edin (Alpha 0xFF ilə doldurulur)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## İnterfeys izahı

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: tam ədəddə saturasiya kəsilməsi `[0, 255]`-ə, eləcə də tək piksel BT.601 studio-swing parlaqlıq hesablaması
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: sıx və ya addımlı RGB8 / RGBA8-dən makroblok kənar doldurulması ilə Y/U/V düzüləri
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: tam çərçivə YUV420 bilinear xroma yüksəldirmə ilə RGB8 / RGBA8-ə çevrilmə
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: sətir üzrə yuxarı/aşağı xroma kontekstini birləşdirərək axıncı yüksəldirmə ilə RGB8 / RGBA8-ə bərpa

## Performans qiymətləndirməsi

${ ./bench.md }

Qiymətləndirmə mənbə kodları və qrafik skriptləri üçün [color/bench](https://github.com/anydb-run/api/tree/main/color/bench) baxın.
