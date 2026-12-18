# color

Библиотека за BT.601 трансформација на боен простор и билинеарно упсемплирање на хромината за кодирање и декодирање на слики. Според бекендот се овозможени ARMv8 NEON и x86_64 AVX2 / AVX-512 (Native распоредување во времето на извршување), Wasm SIMD128 и нула-гранков LUT претрага (Wasm-GC / JS); сите цели даваат битски идентичен излез.

Вклучува RGB8 / RGBA8 кон макроблок-порамнето YUV420 (`rgb_to_yuv420`, `rgba_to_yuv420`), целосна рамка YUV420 и по-редовно билинеарно упсемплирање на хромината за враќање во RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), како и алатки за секцирање на сатурација и пресметка на јачина на светлина.

## Примери за употреба

Внесете во `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Кодирајте RGB8 слика во YUV420 рамни површини, потоа упсемплирајте ја обратно во RGBA8:

```moonbit
// Подгответе RGB8 влез и Y/U/V излезни рамни површини
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Конвертирајте RGB8 и пополнете ги YUV420 рамни површини
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Користете билинеарно упсемплирање на хромината за враќање RGBA8 пиксели (Alpha пополнет со 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Опис на интерфејсот

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: Целобројно секцирање на сатурација во `[0, 255]` и пресметка на јачина на светлина за единечен пиксел според BT.601 studio-swing
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: Компактно или со чекор RGB8 / RGBA8 кон Y/U/V рамни површини со пополнување до рабовите на макроблокот
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: Целосна рамка YUV420, билинеарно упсемплирање на хромината кон RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: По редови, комбинирајќи горен и долен хромински контекст, стриминг упсемплирање за враќање RGB8 / RGBA8

## Перформансни мерења

${ ./bench.md }

Изворен код за мерења и скрипта за цртање графикони: [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
