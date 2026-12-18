# blake3

ספריית BLAKE3 לגיבוב קריפטוגרפי ולאימות עצי Merkle תת-גזעיים לפי חסימות, שתאימות לממשק ולהתנהגות של מפרט Rust [b3_tree](https://github.com/u220/b3_tree).

תומכת בגיבוב חד-פעמי, בסיכום זורם עלייתי, בהרחבת פלט באורך שרירותי באמצעות XOF, באותנטיקציית מסר עם מפתח, בהפקת מפתח מבוססת הקשר, בקריאות חוזרות על גיבוב תת-גזעי לכל חסימה ובמיזוג זורם של חסימות (`Merger`). במטרות Native מופעלות הרחבות C עם הפצה בזמן ריצה ל-ARMv8 NEON ול-x86_64 AVX-512F+BW / AVX2; במטרות Wasm מופעלת דחיסה מקבילה באמצעות SIMD128; ובמטרות Wasm-GC ו-JS רץ יישום סקלרי ללא הקצאות באמצעות רישומים.

## דוגמאות שימוש

הוסיפו ב־`moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

חישוב סיכום תקני, גיבוב עם מפתח ומיזוג עלייתי לפי חסימות:

```moonbit
// האשחה חד־פעמית סטנדרטית והאשחת פרוסות
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// אותנטיקציה עם מפתח והפקת מפתח מהקשר
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// פלט חד-פעמי של גיבוב תת-גזעי לכל חסימה, לשימוש בהמשך העברה מנקודת קריסה ובאימות חסימות
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// חישוב נפרד של גיבוב תת-גזעי לחסימת נתונים יחידה בהזחה נתונה, ולאחר מכן מיזוג מסודר לשחזור הגיבוב השורש
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

גיבוב זורם עלייתי, קריאות חוזרות על גיבוב תת-גזעי לכל חסימה ומיזוג זורם לשורש:

```moonbit
// כתילה זורמת סטנדרטית ותפוקה מורחבת (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// כתיבה זורמת והפעלת קריאה חוזרת על גיבוב תת-גזעי בכל גבול חסימה
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// שימוש בממזג זורם כדי לדחוף גיבובים תת-גזעיים לפי הסדר ולשחזר את הגיבוב השורש
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## תיאור הממשק

### סיכומים בסיסיים ומצבי מפתח

- `empty_hash()`: משיב את הסיכום התקני של BLAKE3 עבור קלט ריק
- `hash(data)`: מחשב את הסיכום התקני של `BytesView`
- `hash_xof(data, out_len)`: יוצר סיכום עם תפוקה מורחבת באורך הבתים המוגדר
- `keyed_hash(key, data)`: מחשב BLAKE3-MAC באמצעות מפתח
- `derive_key(context, key_material)`: מפיק מפתח מבוסס מחרוזת הקשר להפרדת תחומים
- `hash_uint64_block(m0, ..., m15, block_len)`: מבצע דחיסה ללא הקצאות על חסימה יחידה שהוטענה לרישומי המסר ומחזיר את 64 הביטים הראשונים כמספר בסדר little-endian

### עצי חסימות ומיזוג מקבילי

- `hash_with(data, on_block, block_size?)`: עובר על החסימות לפי גודל חסימה שהוא חזקה של 2, פולט עבור כל חסימה `(offset, block_len, sub_hash)` ומחזיר את הגיבוב השורש
- `hash_blocks(data, block_size?)`: מחזיר טבלה `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: מחשב בנפרד את הגיבוב התת-גזעי של חסימת נתונים יחידה המיושרת למיקום `offset` (כאשר האורך הכולל אינו עולה על גודל חסימה יחידה, מגדירים `is_only = true`)
- `merge_root(hashes)`: ממזג בבת אחת גיבובים תת-גזעיים מסודרים של חסימות כדי לשחזר את הסיכום השורש
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` — מיזוג זורם עלייתי של גיבובים תת-גזעיים

### חישוב זורם הדרגתי וקבועים

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: בונה סוגים שונים של מכשירי גיבוב זורמים
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: הוספה עלייתית של נתוני `BytesView`, שליפת סיכום או איפוס המצב
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: קבועי אורך תקניים
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength` — מספק שיטת `message()`

## הערכת ביצועים

${ ./bench.md }

קוד בדיקות וסקריפטי יצירת גרפים נמצאים ב-[blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench).
