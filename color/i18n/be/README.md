# color

Бібліятэка канверсіі каляровай прасторы BT.601 і білінейнага апасэмплінгу хрома для кадавання і дэкадавання вобразаў. Падтрымліваюцца бэкенды: ARMv8 NEON, x86_64 AVX2 / AVX-512 (дыспавананне ў Native у час выканання), Wasm SIMD128 і безгаліністы LUT-пошук (Wasm-GC / JS). Выніковыя дадзеныя на ўсіх мэтаў платформах біт-ідэнтычныя.

Уключае перавод RGB8 / RGBA8 у макраблакаванае YUV420 (`rgb_to_yuv420`, `rgba_to_yuv420`), поўнакадравы і па радках білінейны апасэмплінг хрома з YUV420 у RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), а таксама інструменты насычальнага абмежавання і вылічэння яркасці.

## Прыклад выкарыстання

Увядзенне ў `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

Кадаванне вобраза RGB8 у плоскасці YUV420, потым апасэмплінг і вяртанне ў RGBA8:

```moonbit
// Падрыхтаваць уваходны RGB8 і выхадныя плоскасці Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// Канверсія RGB8 і запаўненне плоскасцей YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Білінейны апасэмплінг хрома для вяртання пікселяў RGBA8 (Alpha запаўняецца 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Апісанне інтэрфейсу

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: цэлалікавае насычальнае абмежаванне да `[0, 255]`, а таксама вылічэнне яркасці аднаго пікселя ў BT.601 studio-swing
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: шчыльнае або з крокам RGB8 / RGBA8 у плоскасці Y/U/V з макраблакавым запаўненнем краёў
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: поўнакадравы YUV420, білінейны апасэмплінг хрома, перавод у RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: па радках з кантэкстам хрома звюч і знізу, паточны апасэмплінг для вяртання ў RGB8 / RGBA8

## Вымярэнне прадукцыйнасці

${ ./bench.md }

Крынічны код тэстаў і скрипты пабудовы графікаў: [color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
