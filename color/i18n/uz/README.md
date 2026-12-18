# color

Tasvirlarni kodlash va dekodlash uchun moʻljallangan BT.601 rang fazosi oʻtkazish va ikki chiziqli xromatik yuqoriga namunalash kutubxonasi; orqa qismga qarab ARMv8 NEON hamda x86_64 AVX2 / AVX-512 (Native ish vaqtida taqsimlash), Wasm SIMD128 hamda nol tarmoqli LUT jadvaldan qidirish (Wasm-GC / JS) rejimlari alohida ishga tushiriladi, har bir maqsad chiqish bitlari bir xil.

RGB8 / RGBA8 ni makroblokga mos YUV420 ga oʻtkazish (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420 toʻliq kadr va qatorma-qator ikki chiziqli xromatik yuqoriga namunalash orqali RGB8 / RGBA8 ni tiklash (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), shuningdek toʻyinganlikni cheklash va yorqinlikni hisoblash vositalarini oʻz ichiga oladi.

## Ishlatish misoli

`moon.pkg` ga kiritish:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 tasvirini YUV420 tekisligiga kodlash, soʻngra yuqoriga namunalab RGBA8 ga tiklash:

```moonbit
// RGB8 kirish va Y/U/V chiqish tekisliklarini tayyorlash
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 ni oʻzgartirib, YUV420 tekisliklarini toʻldirish
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// Ikki chiziqli xromatik yuqoriga namunalash orqali RGBA8 piksellarni tiklash (Alpha 0xFF bilan toʻldiriladi)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## Interfeys tushuntirishlari

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: butun sonli qiymatni `[0, 255]` oraligʻiga toʻyinganlik bilan cheklash hamda bitta piksel uchun BT.601 studio-swing yorqinligini hisoblash
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: zich yoki qadamli RGB8 / RGBA8 ni makroblok cheti toʻldirilgan Y/U/V tekisliklariga oʻtkazish
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: butun YUV420 kadrini ikki chiziqli xromatik yuqoriga namunalash orqali RGB8 / RGBA8 ga oʻzgartirish
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: qator boʻyicha yuqori va quyi xromatik kontekstni birlashtirib, oqimli tarzda RGB8 / RGBA8 ni yuqoriga namunalash orqali tiklash

## Unumdorlik baholashi

${ ./bench.md }

Baholash manba kodi va grafik chizish skriptlari [color/bench](https://github.com/anydb-run/api/tree/main/color/bench) da mavjud.
