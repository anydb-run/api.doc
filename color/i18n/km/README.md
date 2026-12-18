# color

បណ្តាញឯកសារសម្រាប់បម្លែងលំហពណ៌ BT.601 និងធ្វើសំយោគពណ៌ក្រឡាតាមប្រព័ន្ធបន្ទាត់ពីរ សម្រាប់ការកូដនិងដកកូដរូបភាព ដោយបើកប្រើ ARMv8 NEON និង x86_64 AVX2 / AVX-512 (ចែកចាយនៅពេលដំណើរការ Native) ព្រមទាំង Wasm SIMD128 និងការស្វែងរកតារាង LUT គ្មានសាខា (Wasm-GC / JS) ដាច់ដោយឡែកតាមផ្នែកខាងក្រោយ ដោយផលលទ្ធផលនៃគោលដៅនីមួយៗមានប៊ីតដូចគ្នា។

រួមមានការបម្លែង RGB8 / RGBA8 ទៅជា YUV420 ដែលតម្រឹមតាមប្លុកធំ (`rgb_to_yuv420`  `rgba_to_yuv420`) ការសំយោគពណ៌ក្រឡាតាមប្រព័ន្ធបន្ទាត់ពីរសម្រាប់ក្រឡាពណ៌ YUV420 ទាំងស្រុង និងតាមត្រង់ ដើម្បីស្តារ RGB8 / RGBA8 ឡើងវិញ (`yuv420_to_rgb`  `yuv420_to_rgba`  `yuv420_fancy_row_to_rgb`  `yuv420_fancy_row_to_rgba`) ព្រមទាំងឧបករណ៍កាត់កម្រិតឱ្យស្កប់ និងគណនាភាពភ្លឺ។

## ឧទាហរណ៍ប្រើប្រាស់

នាំចូលក្នុង `moon.pkg`៖

```moonbit
import {
  "anydb/api/color",
}
```

កូដរូបភាព RGB8 ទៅជា YUV420 ប្លង់ រួចធ្វើសំយោគឡើងវិញទៅជា RGBA8៖

```moonbit
// ត្រៀមបញ្ចូល RGB8 និងប្លង់ផលិត Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// បម្លែង RGB8 ហើយបំពេញប្លង់ YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// ប្រើសំយោគពណ៌ក្រឡាប្រព័ន្ធបន្ទាត់ពីរដើម្បីស្តារភីកសែល RGBA8 ឡើងវិញ (បំពេញ Alpha ជា 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## ការពិពណ៌នាអំពីចំណុចប្រទាក់

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`៖ កាត់តម្លៃគត់ឱ្យស្កប់ទៅក្នុង `[0, 255]` និងគណនាភាពភ្លឺ BT.601 studio-swing សម្រាប់ភីកសែលនីមួយៗ
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`៖ បម្លែង RGB8 / RGBA8 ដែលមានទំហំសង្ខប់ ឬមានជំហាន ទៅជាប្លង់ Y/U/V ដែលបំពេញតាមគែមប្លុកធំ
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`៖ សំយោគពណ៌ក្រឡាប្រព័ន្ធបន្ទាត់ពីរលើ YUV420 ទាំងស្រុង ដើម្បីបម្លែងទៅជា RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`៖ ស្តារ RGB8 / RGBA8 ឡើងវិញតាមត្រង់ ដោយប្រើបរិបទពណ៌ក្រឡាខាងលើនិងខាងក្រោមក្នុងទម្រង់លំហូរ

## ការវាយតម្លៃប្រសិទ្ធភាព

${ ./bench.md }

ឯកសារប្រភពសម្រាប់វាយតម្លៃ និងស្គ្រីបគូរគំនូរមាននៅ [color/bench](https://github.com/anydb-run/api/tree/main/color/bench)។
