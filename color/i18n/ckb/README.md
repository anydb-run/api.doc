# color

کتێبخانەی گۆڕینی بۆشایی ڕەنگی BT.601 و نموونەبرداری سەرەوەی دووهێڵی کروماتیک بۆ کۆدکردن و کۆدشکاندنی وێنە؛ بەپێی backend، ARMv8 NEON و x86_64 AVX2 / AVX-512 (دابەشکردنی کاتی جێبەجێکردنی Native) و Wasm SIMD128 و لێکۆڵینەوەی خولی LUTی بێ‌شاخ (Wasm-GC / JS) چالاک دەکرێن؛ دەرچوونی هەموو ئامانجەکان هەمان ژمارەی بیت دەدات.

لەخۆدەگرێت: گۆڕینی RGB8 / RGBA8 بۆ YUV420ی هاوتای بلۆکی مەکڕۆ (`rgb_to_yuv420`، `rgba_to_yuv420`)، نموونەبرداری سەرەوەی دووهێڵی کروماتیک بۆ فریمی تەواو و ڕیزبەڕیز بۆ گەڕاندنەوەی RGB8 / RGBA8 (`yuv420_to_rgb`، `yuv420_to_rgba`، `yuv420_fancy_row_to_rgb`، `yuv420_fancy_row_to_rgba`)، هەروەها ئامرازەکانی سنووردارکردنی تێربوون و هەژمارکردنی ڕووناکی.

## نموونەی بەکارهێنان

لە `moon.pkg`دا بنێ:

```moonbit
import {
  "anydb/api/color",
}
```

وێنەی RGB8 بکۆد بکە بۆ تەختی YUV420، پاشان بە نموونەبرداری سەرەوە بگەڕێنەوە بۆ RGBA8:

```moonbit
// ئامادەکردنی هاتنی RGB8 و تەختەکانی دەرچوونی Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// گۆڕینی RGB8 و پڕکردنەوەی تەختەکانی YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// گەڕاندنەوەی پیکسڵەکانی RGBA8 بە نموونەبرداری سەرەوەی دووهێڵی کروماتیک (Alpha بە 0xFF پڕ دەکرێتەوە)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## ڕوونکردنەوەی ڕووکار

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: سنووردارکردنی ژمارەی تەواو بۆ `[0, 255]`، هەروەها هەژمارکردنی ڕووناکیی BT.601 studio-swing بۆ پیکسڵێکی تاک
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: گۆڕینی RGB8 / RGBA8ی چڕ یان بە هەنگاو بۆ تەختەکانی Y/U/V کە لە کەناری بلۆکی مەکڕۆ پڕ کراونەتەوە
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: گۆڕینی YUV420ی تەواوی فریم بۆ RGB8 / RGBA8 بە نموونەبرداری سەرەوەی دووهێڵی کروماتیک
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: گەڕاندنەوەی RGB8 / RGBA8 بە نموونەبرداری سەرەوەی ڕیزبەندی، بە بەکارهێنانی سیاقی کروماتیکی سەرەوە و خوارەوە

## هەڵسەنگاندنی کارایی

${ ./bench.md }

کۆدی سەرچاوەی هەڵسەنگاندن و سکریپتی وێنەکێشان لە [color/bench](https://github.com/anydb-run/api/tree/main/color/bench)دایە.
