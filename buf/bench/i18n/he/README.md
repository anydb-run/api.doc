# buf/bench

ערכת בנצ'מרק לזיכרון מטמון בתים בביצועים גבוהים ולסריקה ללא העתקה, המשווה בין [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` ו-`ReadBuf`) לבין הספרייה הסטנדרטית `@buffer.Buffer`, `BytesView` וכן למימושים של ניתוח סקלרי.

## אופן ההפעלה

הרצת בנצ'מרק ה-release תחת Native או Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

הרצה באמצעות סקריפט הבנצ'מרק להפיקת תרשימי השוואה או ניתוח נקודות צוואר:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## פריטי ההערכה

- `push_u32_le_4k` / `push_u64_le_4k`: כתילה מרוכזת של מספרים שלמים חסרי סימן ב-32 וב-64 סיביות בסדר ביט קטן
- `push_bytes_64k` / `push_utf8_4k`: הצמדת נתחי בתים גדולים וכתילת קידוד מחרוזות ב-ASCII/UTF-8
- `frame_mux_4k`: כתילה מרובת מסגרות של חבילות בינאריות עם מילוי לאחור של האורך באמצעות `patch_uint32_le`
- `find_byte_4k` / `find_crlf_4k`: סריקה מהירה ב-`ReadBuf` של בת יחיד (`\n`) ושל תו שורת החדש (`\r\n`)
- `parse_i64_64x18`: ניתוח מרוכז של מספרים עשרוניים ב-ASCII באמצעות `ReadBuf::parse_ascii_int64`
