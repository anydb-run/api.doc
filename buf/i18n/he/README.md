# buf

ספריית בופרי בייטים ניתנת להרחבה ללא העתקה, בופרי קריאה סטרימיים בחלון גולש וקריאה/כתיבה של מספרים שלמים בפורמטים big-endian ו-little-endian, התומכת במטרות Native, Wasm-GC, Wasm ו-JS.

משתמשת ב-`FixedArray[Byte]` כאחסון רציף בשכבה התחתונה; בצד הכתיבה, `ByteBuf` מספק כתיבה מקוונת של מספרים שלמים ומילוי מקומי, ובצד הקריאה, `ReadBuf` מספק חלון גולש בזמן לינארי ממוצע וקריאה ללא העתקה של מספרים שלמים, ASCII, UTF-8 ומפריצי שורות, עם הקטנת נפח והחזרת זיכרון במצב פנוי.

## דוגמאות שימוש

מביאים ב-`moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

משתמשים ב-`ByteBuf` להרכבת הודעות בינאריות ולמילוי מחדש של האורך, וב-`ReadBuf` לניתוח זורם של חבילות נתונים:

```moonbit
// יצירת בופר כתיבה לפי הנפח המוצע, כתיבה סדרתית של מזהה, אורך מקום תפוס ונתונים
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// שימוש בבופר קריאה גולש לקריאה אינקרמנטלית של שדות ומפריצי שורות
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## תיאור הממשקים

### בופר כתיבה

- `ByteBuf(capacity?)`: יצירת בופר כתיבה עם נפח התחלתי אופציונלי
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: בדיקת מספר הבתים שנכתבו, הנפח התחתון וה-`FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: איפוס בופר, התאמת אורך או הקטנת נפח במצב פנוי
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: הוספת בת יחיד, מקטע מערך באורך קבוע, `BytesView`, טקסט UTF-8 ומספר עשרוני ללא הקצאה
- `utf8_byte_length(text)`: חישוב אורך UTF-8 ללא הקצאה, תואם למספר הבתים של `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: הוספת מספרים שלמים בפורמט little-endian ומילוי מקומי
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: הוספת מספרים שלמים בפורמט big-endian ומילוי מקומי
- `view()` / `to_bytes()`: החזרת `BytesView` ללא העתקה של הטווח שנכתב או יצוא `Bytes` בלתי־משתנה

### בופר קריאה גולש

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: יצירת בופר קריאה סטרימי עם נפח קבוע וסף עליון להחזרת זיכרון במצב פנוי
- `push(chunk)` / `consume(n)` / `clear()`: הוספת מקטע, הזזת חלון הצריכה קדימה, והקטנת נפח חזרה לנפח הקבוע כאשר הצריכה חורגת מהגבול ומתאפסת
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: בדיקת החלון שלא נקרא, תמיכה בקריאה לפי מפתח, חתך תצוגה ללא העתקה וחילוץ בתים
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: קריאת מספרים שלמים בפורמטים big-endian ו-little-endian ללא העתקה
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: ניתוח מספרים עשרוניים ASCII עם סימן באמצעות SWAR ללא הקצאה, כולל בדיקת סף־עודף
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: בדיקת ASCII ללא העתקה, השוואה מתעלמת מרישיות ופענוח מחרוזות
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: חיפוש מיקומים של בת יחיד, CRLF ומפריק שורות ריקה

### כלים להמרה בין בופר קבוע לבתי טקסט

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: קריאת מספרים שלמים מההזזה המצוינת ב-`BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: קריאה וכתיבה ישירות בפורמט little-endian ל-`FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: המרה דו־כיוונית בין בתים ב-Latin-1 למחרוזות JS חד־בתיות

## הערכת ביצועים

${ ./bench.md }

קוד הבדיקות וסקריפטים ליצירת גרפים מופיעים ב-[buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
