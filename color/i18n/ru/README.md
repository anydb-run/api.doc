# color

Библиотека конвертации цветового пространства BT.601 и билинейного увеличения хрома для кодирования/декодирования изображений: в зависимости от бэкенда активируются ARMv8 NEON и x86_64 AVX2 / AVX-512 (нативная рантайм-диспетчеризация), Wasm SIMD128 и табличное обращение LUT без ветвлений (Wasm-GC / JS); вывод всех целевых платформ бит-идентичен.

Включает конвертацию RGB8 / RGBA8 в YUV420 с выравниванием по макроблокам (`rgb_to_yuv420`, `rgba_to_yuv420`), билинейное увеличение хрома YUV420 на полный кадр и построчное восстановление RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), а также инструменты насыщающего усечения и расчёта яркости.

## Примеры использования

Импорт в `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Кодирование изображения RGB8 в плоскости YUV420, затем увеличение и восстановление в RGBA8:

```moonbit
// Подготовка входных данных RGB8 и выходных плоскостей Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Конвертация RGB8 и заполнение плоскостей YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Билинейное увеличение хрома для восстановления пикселей RGBA8 (Alpha заполнено 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Описание API

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: целочисленное насыщающее усечение до `[0, 255]`, а также расчёт яркости BT.601 (studio-swing) для одного пикселя
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: компактные или с шагом RGB8 / RGBA8 в плоскости Y/U/V с заполнением краёв макроблока
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: билинейное увеличение хрома YUV420 на весь кадр с преобразованием в RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: построчное потоковое увеличение с учётом контекста хрома сверху и снизу для восстановления RGB8 / RGBA8

## Бенчмарки

${ ./bench.md }

Исходный код бенчмарков и скрипты построения графиков см. в [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
