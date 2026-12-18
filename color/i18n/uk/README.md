# color

Бібліотека перетворення кольорового простору BT.601 та білінійного апскейлу хроміності для кодування/декодування зображень; за бекендами окремо вмикає ARMv8 NEON та x86_64 AVX2 / AVX-512 (диспетчеризація під час виконання Native), Wasm SIMD128 та безгалужне LUT-шукування (Wasm-GC / JS); вихід на всіх цільових платформах ідентичний біт у біт.

Містить перетворення RGB8 / RGBA8 у YUV420 з вирівнюванням по макроблоках (`rgb_to_yuv420`, `rgba_to_yuv420`), білінійний апскейл хроміності цілого кадру YUV420 та по рядках для відновлення RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), а також засоби насиченого обрізування та обчислення яскравості.

## Приклад використання

Додати в `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Закодувати зображення RGB8 у площини YUV420, потім відновити апскейлом до RGBA8:

```moonbit
// Підготувати вхід RGB8 та вихідні площини Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Перетворити RGB8 та заповнити площини YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Використати білінійний апскейл хроміності для відновлення пікселів RGBA8 (Alpha заповнено 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Опис інтерфейсу

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: ціле насичене обрізування до `[0, 255]` та обчислення яскравості окремого пікселя BT.601 studio-swing
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: компактний або із кроком RGB8 / RGBA8 → площини Y/U/V з доповненням по краях макроблоку
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: білінійний апскейл хроміності цілого кадру YUV420 → RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: по рядках зі стрімовим апскейлом з контекстом хроміності зверху/знизу для відновлення RGB8 / RGBA8

## Бенчмарки

${ ./bench.md }

Джерельний код бенчмарків та скрипти побудови графіків див. [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
