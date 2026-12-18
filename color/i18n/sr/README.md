# color

Библиотека за BT.601 конверзију простора боја и билинеарног узорковања хроматске компоненте за кодирање/декодирање слика, која по backend-у активира ARMv8 NEON и x86_64 AVX2 / AVX-512 (нативна runtime диспачера), Wasm SIMD128 и LUT претрагу без гранања (Wasm-GC / JS), уз идентичан битни излаз на свим циљевима.

Садржи конверзију RGB8 / RGBA8 у макроблок-поравнати YUV420 (`rgb_to_yuv420`, `rgba_to_yuv420`), билинеарно узорковање хроматске компоненте YUV420 у целом кадру и по редовима за реконструкцију RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), као и алате за клиповење и прорачун осветљености.

## Пример коришћења

Увођење у `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Кодирање RGB8 слике у YUV420 раване, затим узорковање хроматске компоненте за реконструкцију RGBA8:

```moonbit
// Припрема RGB8 улаза и Y/U/V излазних равани
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Конверзија RGB8 и попуњавање YUV420 равани
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Билинеарно узорковање хроматске компоненте за реконструкцију RGBA8 пиксела (Alpha попуњен са 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Опис интерфејса

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: целио-бројно клиповење у `[0, 255]`, као и BT.601 studio-swing прорачун осветљености за један пиксел
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: компактни или са кораком RGB8 / RGBA8 у Y/U/V равни са попуњавањем до ивица макроблока
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: билинеарно узорковање хроматске компоненте за цео кадар YUV420 у RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: стримо узорковање по редовима са горњим и доњим контекстом хроматске компоненте за реконструкцију RGB8 / RGBA8

## Евалуација перформанси

${ ./bench.md }

Изворни код и скрипте за цртање графикона на [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
