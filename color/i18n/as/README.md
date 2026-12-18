# color

ইমেজ এনকোডিং-ডিকোডিংৰ বাবে BT.601 ৰং-স্থান ৰূপান্তৰ আৰু দ্বৈত-ৰৈখিক ক্ৰোমাণ্স আপচেম্পলিং লাইব্ৰেৰী, বেকএণ্ড অনুসৰি ARMv8 NEON আৰু x86_64 AVX2 / AVX-512 (Native ৰানটাইমত বিতৰণ), Wasm SIMD128 আৰু শূন্য-শাখা LUT অনুসন্ধান (Wasm-GC / JS) সক্ৰিয় কৰা হৈছে, প্ৰতিটো লক্ষ্যৰ আউটপুট বিট একে।

ইয়াত RGB8 / RGBA8-ক মেক্ৰোব্লক-সংৰেখিত YUV420-লৈ ৰূপান্তৰ (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420-ৰ সম্পূৰ্ণ ফ্ৰেম আৰু প্ৰতিটো শাৰীৰ দ্বৈত-ৰৈখিক ক্ৰোমাণ্স আপচেম্পলিংৰ জৰিয়তে RGB8 / RGBA8 পুনৰুদ্ধাৰ (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), লগতে সেচুৰেচন ক্লেম্পিং আৰু উজ্জ্বলতা গণনাৰ সঁজুলি অন্তৰ্ভুক্ত।

## ব্যৱহাৰৰ উদাহৰণ

`moon.pkg`-ত অন্তৰ্ভুক্ত কৰক:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 ইমেজক YUV420 প্লেন হিচাপে এনকোড কৰি, তাৰ পিছত আপচেম্পল কৰি RGBA8-লৈ পুনৰুদ্ধাৰ কৰক:

```moonbit
// RGB8 ইনপুট আৰু Y/U/V আউটপুট প্লেন প্ৰস্তুত কৰক
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 ৰূপান্তৰ কৰি YUV420 প্লেন পূৰ্ণ কৰক
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// দ্বৈত-ৰৈখিক ক্ৰোমাণ্স আপচেম্পলিং ব্যৱহাৰ কৰি RGBA8 পিক্সেল পুনৰুদ্ধাৰ কৰক (Alpha 0xFF-ৰে পূৰ্ণ কৰা হয়)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## ইণ্টাৰফেচৰ বিৱৰণ

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: পূৰ্ণসংখ্যা মানক `[0, 255]`-লৈ সেচুৰেট কৰি ক্লেম্প কৰা, আৰু এটা পিক্সেলৰ BT.601 studio-swing উজ্জ্বলতা গণনা
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: সংকুচিত বা স্ট্ৰাইডযুক্ত RGB8 / RGBA8-ক মেক্ৰোব্লকৰ কিনাৰা পূৰ্ণ কৰা Y/U/V প্লেনলৈ ৰূপান্তৰ
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: সম্পূৰ্ণ YUV420 ফ্ৰেমৰ দ্বৈত-ৰৈখিক ক্ৰোমাণ্স আপচেম্পলিংৰ জৰিয়তে RGB8 / RGBA8-লৈ ৰূপান্তৰ
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: শাৰী অনুসৰি ওপৰ-তলৰ ক্ৰোমাণ্স পৰিৱেশ একত্ৰিত কৰি স্ট্ৰীমিং আপচেম্পলিংৰ জৰিয়তে RGB8 / RGBA8 পুনৰুদ্ধাৰ

## কাৰ্যক্ষমতা মূল্যায়ন

${ ./bench.md }

মূল্যায়নৰ ছৰ্সকোড আৰু চিত্ৰ অংকন স্ক্ৰিপ্ট [color/bench](https://github.com/anydb-run/api/tree/main/color/bench)-ত উপলব্ধ।
