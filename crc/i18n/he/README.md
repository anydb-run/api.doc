# crc

ספריית בדיקת יתרות מחזורית (CRC) המיושנת כולה ב-MoonBit, התומכת במטרות Native, Wasm-GC, Wasm ו-JS.

כוללת CRC16-XMODEM ו-CRC16-CCITT-FALSE מובנים, וכן CRC32 ו-CRC32C עם מיצוי טבלאות חיפוש מקביליות; כמו כן מספקת מחשבון זרם אינקרמנטלי וממשק מיזוג מטריצות GF(2).

## דוגמאות שימוש

הקלדה ב-`moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

חישוב חד-פעמי או חישוב אינקרמנטלי לפי נתחים ומיזוג ערכי בדיקה:

```moonbit
// חישוב חד-פעמי של CRC16-XMODEM, CRC32 ו-CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// חישוב אינקרמנטלי לפי נתחים ואז איפוס לשימוש חוזר
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// מיזוג ערכי בדיקה של שני מקטעי נתונים ללא צורך במקור
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## אלגוריתמים ומאפיינים

- כל הממשקים מקבלים `BytesView`; קריאה לפי נתחים אינה דורשת העתקה
- CRC32 ו-CRC32C משתמשים בלולאה ראשית המבוססת על טבלאות חיפוש חתוכות; כל איטרציה מעבירה מספר בתים במקביל כדי להגביר יבול על נתונים גדולים
- `crc32_combine` ו-`crc32c_combine` מבוססים על חזרי-כבד GF(2) (מהירה), וממזגים ערכי בדיקה של מקטעים בזמן לוגריתמי

## תיאור הממשקים

### בדיקות 16 סיביות

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: חישוב חד-פעמי של CRC16-XMODEM לנתח בתים או למחרוזת ASCII טהורה (ערך התחלתי אפסים בלבד; מתאים להאש של סלוכי אשכול)
- `crc16_ccitt(data)`: חישוב חד-פעמי של CRC16-CCITT-FALSE
- `Crc16::xmodem()` / `Crc16::ccitt()`: בניית מחשבון אינקרמנטלי, בשימוש יחד עם `update(chunk)`, `finalize()`, `reset()`

### בדיקות 32 סיביות

- `crc32(data)` / `crc32c(data)`: חישוב חד-פעמי של ערכי בדיקה IEEE 802.3 ו-Castagnoli
- `Crc32::ieee()` / `Crc32::castagnoli()`: בניית מחשבון אינקרמנטלי, בשימוש יחד עם `update(chunk)`, `finalize()`, `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: מיזוג ערכי בדיקה של שני מקטעים סמוכים לערך בדיקה של הנתונים המחוברים

הקוד המקור והבדיקות נמצאים ב-[crc](https://github.com/anydb-run/api/tree/main/crc).
