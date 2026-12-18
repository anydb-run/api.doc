# hix/bench

סוּיט בדיקות למיקרו-בנצ'מרק ולביצועי תזמון מקצה לקצה של מסגרת RPC של `hix`, הכולל קידוד ופירוק של פרוטוקול החוט, קידוד Cookie ופיזור בקשות מקבילות בשרת, בהשוואה למימוש ההתייחסות המקורי של `hix` ב-Rust.

הרכיבים המרכזיים מופיעים ב-[hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) ו-[hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## אופן ההפעלה

הפעלת בנצ'מרק גרסת release במצב Native או Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

הפעלת כלל הבנצ'מרקים במצבי Native, Wasm-GC וקבוצת הבקרה של Rust ויצירת סיכום:

```bash
bun ./hix/bench/script/run.js
```

## פריטי ההערכה

- `frame_encode_16` / `frame_encode_into_16`: קידוד עצמאי של מסגרות תגובה בכמות גדולה וקידוד באמצעות שימוש חוזר בבייפר
- `frame_decode_16` / `frame_decode_view_16`: פירוק מלא של מסגרות תגובה בכמות גדולה וסיור בתצוגה ללא העתקה
- `call_li_roundtrip_8`: קידוד ופירוק של `icode` לבקשות בכמות גדולה מסוג `CallLi`, כולל אימות פרמטרים במסלול הלוך-חזור
- `b64url_roundtrip_64`: יבולת קידוד ופירוק base64url של Cookie של התקן
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: תזמון מקצה לקצה של קריאה יחידה מסוג unary, קריאות מקבילות בכמות גדולה ודחיפת זרם בשרת
- `cookie_i_existing`: זמן ההפעלה של מסלול RPC מלא עם הרכבת מידלוור `CookieI` ושימוש ב-Cookie תקין של התקן
