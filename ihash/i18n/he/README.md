# ihash

ספריית גביה, XOF וזרמי מפתח ניתנים לדילוג במהירות גבוהה, המבוססת על פונקציית מחזור AES וקיפול עץ רב-שכבתי ב-SIMD; ההתנהגות תואמת את פרוטוקול [ihash](https://github.com/u220/ihash) של Rust, ולכל יעדי הביצוע פלט סיביות אחיד.

יעד Native משתמש ב-AES של ARMv8 Crypto וב-AVX-512 VAES / AES-NI של x86_64 (התפלגות בזמן הרצה, נסיגה לסקלרי עבור מעבדים ללא הוראות חומרה); יעד Wasm מפעיל AES של SIMD128 VPERM; יעדי Wasm-GC ו-JS מפעילים AES של T-Table ללא הקצאת ערימה, ומספקים תקצירים ברוחבים מרובים, גביה אינקרמנטלי באמצעות `Hasher` וקורא זרמי מפתח מסוג `Stream` התומך ב-`seek` וב-`fork`.

## דוגמאות שימוש

הכללה ב-`moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

חישוב תקצירים ברוחבי סיביות שונים, כתיבה אינקרמנטלית והפקת זרמי מפתח דטרמיניסטיים:

```moonbit
// חישוב חד-פעמי של תקציר 64-סיביתי ותקציר 256-סיביתי
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// כתיבה זרומית אינקרמנטלית של סקלרים ופילוחי בתים
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// יצירת זרם מפתח הניתן למיקום אקראי (seek) ולענף (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## תיאור ממשקים

### חישוב תקצירים

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: מקבלים `BytesView` ללא העתקה ואפשרות לציין `seed`, ומחשבים תקצירים little-endian ברוחבים שונים
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: ממשקי תקציר ללא העתקה למערכות קבועות `FixedArray[Byte]`

### כתיבה אינקרמנטלית וזרמי מפתח

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## בדיקת ביצועים

${ ./bench.md }

קוד המקור לבדיקות הביצועים וסקריפטי הגרפיקה נמצאים ב-[ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
