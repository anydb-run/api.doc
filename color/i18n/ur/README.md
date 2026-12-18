# color

تصویری کوڈنگ و ڈیکوڈنگ کے لیے BT.601 رنگین علاقے کی تبدیلی اور دو لکیری کروما اپسیمپلنگ لائبریری، ہر بیک اینڈ کے لحاظ سے ARMv8 NEON اور x86_64 AVX2 / AVX-512 (نیٹو رن ٹائم میں تقسیم) فعال، Wasm SIMD128 اور بی شعبہ LUT لک (Wasm-GC / JS)، تمام ٹارگیٹس کا آؤٹ پٹ بیٹس میں یکساں۔

RGB8 / RGBA8 کو مائیکرو بلاک متوازن YUV420 میں تبدیل کرنا (`rgb_to_yuv420`، `rgba_to_yuv420`)، YUV420 مکمل فریم اور لائن وار دو لکیری کروما اپسیمپلنگ سے RGB8 / RGBA8 بحال کرنا (`yuv420_to_rgb`، `yuv420_to_rgba`، `yuv420_fancy_row_to_rgb`، `yuv420_fancy_row_to_rgba`)، اور سیچریشن کٹ و برائٹنس کمپوٹیشن ٹولز۔

## استعمال کی مثال

`moon.pkg` میں متعارف کریں:

```moonbit
import {
  "anydb/api/color",
}
```

RGB8 تصویر کو YUV420 پلین میں کوڈ کریں، پھر اپسیمپل کر کے RGBA8 میں بحال کریں:

```moonbit
// RGB8 ان پٹ اور Y/U/V آؤٹ پٹ پلینز کی تیاری
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// RGB8 سے تبدیل کر کے YUV420 پلینز بھریں
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// دو لکیری کروما اپسیمپلنگ سے RGBA8 پکسلز بحال کریں (Alpha کو 0xFF سے بھرا گیا)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## انٹرفیس کی وضاحت

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: انٹیگرل سیچریشن کٹ `[0, 255]` تک، اور سنگل پکسل BT.601 سٹوڈیو سوئنگ برائٹنس کمپوٹیشن
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: ٹائٹ یا اسٹیدِڈ RGB8 / RGBA8 کو مائیکرو بلاک ایج فلڈ Y/U/V پلینز میں تبدیل کرنا
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: مکمل فریم
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`：قطار بہ قطار بالائی اور نچلے کھروما سیاق و سباق کے ہمراہ اسٹریمنگ اپ سیکنگ سے RGB8 / RGBA8 کی بحالی

## کارکردگی کا تجزیہ

${ ./bench.md }

تجزیاتی سورس کوڈ اور پلاٹنگ اسکریپٹ [color/bench](https://github.com/anydb-run/api/tree/main/color/bench) میں دیکھیں۔
