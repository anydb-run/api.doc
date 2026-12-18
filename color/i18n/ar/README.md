# color

مكتبة لتحويل مساحة ألوان BT.601 وأخذ عينات لونية خطية مزدوجة موجهة لترميز وفكّ ترميز الصور، مع تُمكين ARMv8 NEON وx86_64 AVX2 / AVX-512 (توزيع وقت التشغيل الأصلي) وWasm SIMD128 وجدول بحث LUT خالٍ من التفرّع (Wasm-GC / JS) حسب الواجهة الخلفية، مع ضمان اتساق البتّات المُخرَجة لكلّ هدف.

تشمل تحويل RGB8 / RGBA8 إلى YUV420 محاذٍ للكتل الكبيرة (`rgb_to_yuv420`، `rgba_to_yuv420`)، واستعادة RGB8 / RGBA8 من YUV420 عبر أخذ عينات لونية خطية مزدوجة للإطار الكامل وللصفّ الواحد (`yuv420_to_rgb`، `yuv420_to_rgba`، `yuv420_fancy_row_to_rgb`، `yuv420_fancy_row_to_rgba`)، بالإضافة إلى أدوات القصّ المشبّع وحساب السطوع.

## أمثلة على الاستخدام

استيرادها في `moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

ترميز صورة RGB8 إلى مستويات YUV420، ثمّ استعادتها إلى RGBA8 عبر أخذ عينات علويّة:

```moonbit
// إعداد مدخلات RGB8 ومستويات المخرجات Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// تحويل RGB8 وملء مستويات YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// استعادة بكسلات RGBA8 باستخدام أخذ عينات لونية خطية مزدوجة (مع ملء قناة ألفا بـ 0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## وصف الواجهات

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: قصّ قيم صحيحية مشبّعة إلى النطاق `[0, 255]`، وحساب سطوع بكسل واحد وفق معيار BT.601 studio-swing
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: تحويل RGB8 / RGBA8 المدمج أو ذو الخطوة إلى مستويات Y/U/V مع حشوّ حوافّ الكتل الكبيرة
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: تحويل إطار كامل من YUV420 إلى RGB8 / RGBA8 عبر أخذ عينات لونية خطية مزدوجة
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: استعادة RGB8 / RGBA8 عبر أخذ عينات علويّة متدفّق لكلّ صفّ مع مراعاة سياق الألوان العلوي والسفلي

## تقييم الأداء

${ ./bench.md }

يُرجى الرجوع إلى [color/bench](https://github.com/anydb-run/api/tree/main/color/bench) للاطّلاع على كود التقييم وسكربتات الرسم.
