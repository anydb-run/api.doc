# color

ספריית המרת מרחב צבע BT.601 והעלאה בי-לינארית של כרומה לקידוד ופענוח תמונות. לפי backend מופעלים: ARMv8 NEON ו-x86_64 AVX2 / AVX-512 (פיזור בזמן ריצה ב-Native), Wasm SIMD128 וחיווי LUT ללא ענפים (Wasm-GC / JS). בכל היעדים היציאה זהה ביטית.

כולל המרה מ-RGB8 / RGBA8 ל-YUV420 מיושר ל-Macro-Block (`rgb_to_yuv420`, `rgba_to_yuv420`), המרה מ-YUV420 במסגרת מלאה ובשורה לשחזור בי-ליארי של כרומה ל-RGB8 / RGBA8 (`yuv420_to_rgb`, `yuv420_to_rgba`, `yuv420_fancy_row_to_rgb`, `yuv420_fancy_row_to_rgba`), וכן כלי קיטוע רוויה וחישוב בהירות.

## דוגמאות שימוש

ייבוא ב-`moon.pkg`:

```moonbit
import {
  "anydb/api/color",
}
```

קידוד תמונת RGB8 למישורי YUV420, ואז העלאה לשחזור ל-RGBA8:

```moonbit
// הכנת קלט RGB8 ומישורי יציאה Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// המרה מ-RGB8 ומילוי משטחי YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// שחזור פיקסלי RGBA8 באמצעות העלאה בי-לינארית של כרומה (מיפוי Alpha ל-0xFF)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## תיאור ממשקים

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: קיטוע רוויה של שלמים ל-`[0, 255]`, וחישוב בהירות BT.601 studio-swing לפיקסל בודד
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: המרה מ-RGB8 / RGBA8 צפוף או במרווח למישורי Y/U/V מיושרים ל-Macro-Block עם מילוי שפה
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: העלאה בי-לינארית של כרומה במסגרת YUV420 מלאה ל-RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: העלאה זרמית לשורה המשלבת הקשר כרומה עליון-תחתון לשחזור RGB8 / RGBA8

## בדיקות ביצועים

${ ./bench.md }

קוד מקור הבדיקות וסקריפטי האיור נמצאים ב-[color/bench](https://github.com/anydb-run/api/tree/main/color/bench).
