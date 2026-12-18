# color

පින්තාර කේතනය/විකේතනය සඳහා BT.601 වර්ණ අවකාශ පරිවර්තනය සහ ද්විරේඛීය ක්‍රෝමා ඉහළ නැංවීමේ පුස්තකාලය; පිටුපස කොටස් අනුව ARMv8 NEON සහ x86_64 AVX2 / AVX-512 (Native ක්‍රියාකාරී කාල බෙදාහැරීම), Wasm SIMD128 සහ ශාඛා-රහිත LUT සොයාගැනීම (Wasm-GC / JS) වෙන වෙනම සක්‍රිය; සෑම ඉලක්කයකම නිකුතුව බිට්-සමාන.

RGB8 / RGBA8 මහා-බ්ලොක් සමඟ පෙළගැස්වූ YUV420 බවට පරිවර්තනය (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420 පූර්ණ ෆ්‍රේම් සහ පේළි-පේළි ද්විරේඛීය ක්‍රෝමා ඉහළ නැංවීමෙන් RGB8 / RGBA8 ප්‍රතිනිර්මාණය (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), මෙන්ම සන්තෘප්තිකරණ කපාදැලීම සහ දීප්ති ගණනය කිරීමේ මෙවලම්.

## භාවිත උදාහරණය

`moon.pkg` තුළ ඇතුළත් කරන්න:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 පින්තාරයක් YUV420 තල බවට කේතනය කර, ඉහළ නැංවීමෙන් RGBA8 බවට ප්‍රතිනිර්මාණය කරන්න:

```moonbit
// RGB8 ආදානය සහ Y/U/V ප්‍රතිදාන තල සූදානම් කරන්න
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 පරිවර්තනය කර YUV420 තල පුරවන්න
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// ද්විරේඛීය ක්‍රෝමා ඉහළ නැංවීම භාවිතයෙන් RGBA8 පික්සල ප්‍රතිනිර්මාණය කරන්න (Alpha 0xFF වශයෙන් පුරවනු ලැබේ)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## අතුරුමුහුණත් විස්තර

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: පූර්ණ සංඛ්‍යා `[0, 255]` තුළ සන්තෘප්තිකරණය, සහ එක් පික්සලයක BT.601 studio-swing දීප්ති ගණනය
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: සංයුක්ත හෝ පියවර-දුර සහිත RGB8 / RGBA8 මහා-බ්ලොක් දාර-පුරවා Y/U/V තල
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: සම්පූර්ණ ෆ්‍රේම් YUV420 ද්විරේඛීය ක්‍රෝමා ඉහළ නැංවීමෙන් RGB8 / RGBA8 බවට පරිවර්තනය
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: පේළි අනුව ඉහළ/පහළ ක්‍රෝමා සන්දර්භ ඒකාබද්ධ කර ප්‍රවාහාකාරව RGB8 / RGBA8 ප්‍රතිනිර්මාණය

## කාර්යසාධන ඇගයීම

${ ./bench.md }

ඇගයීමේ මූලාශ්‍ර කේතය සහ රූප ඇඳීමේ ස්ක්‍රිප්ට් [color/bench](https://github.com/anydb-run/api/tree/main/color/bench) හි දැක්වේ.
