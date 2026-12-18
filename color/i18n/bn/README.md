# color

ইমেজ কোডেকের জন্য BT.601 কালার স্পেস রূপান্তর ও দ্বিসরগণিতীয় ক্রোমা আপসাম্পলিং লাইব্রেরি, ব্যাকএন্ড অনুযায়ী আলাদাভাবে ARMv8 NEON ও x86_64 AVX2 / AVX-512 (Native রানটাইম ডিসপ্যাচ), Wasm SIMD128 ও জিরো-ব্রাঞ্চ LUT লুকআপ (Wasm-GC / JS) সক্রিয়, প্রতিটি টার্গেটের আউটপুট বিট-একসমান।

এতে রয়েছে RGB8 / RGBA8 থেকে ম্যাক্রোব্লক-সংগত YUV420-তে রূপান্তর (`rgb_to_yuv420`, `rgba_to_yuv420`), YUV420 পূর্ণ ফ্রেম ও প্রতি-লাইন দ্বিসরগণিতীয় ক্রোমা আপসাম্পলিং দ্বারা RGB8 / RGBA8-তে পুনরুদ্ধার (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), এবং স্যাচুরেশন ক্ল্যাম্প ও প্রকাশিতা গণনা টুল।

## ব্যবহারের উদাহরণ

`moon.pkg`-এ ইমপোর্ট করতে:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 ইমেজকে YUV420 প্লেনে এনকোড করা, তারপর আপসাম্পল করে RGBA8-তে পুনরুদ্ধার:

```moonbit
// RGB8 ইনপুট ও Y/U/V আউটপুট প্লেন প্রস্তুত করুন
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 রূপান্তর করে YUV420 প্লেন পূরণ করুন
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// দ্বিসরগণিতীয় ক্রোমা আপসাম্পলিং দিয়ে RGBA8 পিক্সেল পুনরুদ্ধার করুন (Alpha 0xFF-এ পূরণ)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## ইন্টারফেস বিবরণ

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: পূর্ণসংখ্যা স্যাচুরেটিং ক্ল্যাম্প `[0, 255]`-এ, এবং সিঙ্গেল-পিক্সেল BT.601 স্টুডিও-সুইং প্রকাশিতা গণনা
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: সংকীর্ণ বা স্ট্রাইডসহ RGB8 / RGBA8 থেকে ম্যাক্রোব্লক কিনারা-প্যাডিং Y/U/V প্লেনে রূপান্তর
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: পুরো ফ্রেম YUV420 দ্বিসরগণিতীয় ক্রোমা আপসাম্পলিং-এ RGB8 / RGBA8-তে রূপান্তর
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: লাইন-অনু উপরে-নিচে ক্রোমা প্রসঙ্গসহ স্ট্রিমিং আপসাম্পলিং দ্বারা RGB8 / RGBA8 পুনরুদ্ধার

## পারফরম্যান্স মূল্যায়ন

${ ./bench.md }

বেঞ্চমার্ক সোর্স কোড ও প্লটিং স্ক্রিপ্ট দেখুন [color/bench](https://github.com/anydb-run/api/tree/main/color/bench)-এ।
