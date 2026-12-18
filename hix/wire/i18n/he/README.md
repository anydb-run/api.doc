# hix/wire

`hix` — הגדרת פרוטוקול ה־RPC הבינארי וספריית קידוד/פירוק מסגרות ללא העתקה.

הגדרת פורמט הקו לבקשות מקובצות של הלקוח `CallLi` (בקידוד `icode`) ולמסגרות התגובה הזורמות של השרת `Frame`, כולל קידוד ופירוק מובנים של מספרים שלמים ללא סימן באורך משתנה ב־LEB128, מיפוי של אשכולות מצבים וחיבור גבולות מקובצים.

יישום התזמון בזמן הרצה מופיע ב־[hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## דוגמאות שימוש

הכללה ל־`moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

בניית בקשות מקובצות, אימות ופירוק/קידוד מסגרות תגובה:

```moonbit
// בניית קריאה מקובצת הכוללת נתונים מורחבים וחיבור גבולות
let batch = @wire.CallLi(
  [1U],
  [7U],
  [b"\xaa\xbb"],
  extra_li=[@wire.CallExtra(CaptchaAnswer, b"ans")],
)
if batch.check() is None {
  let req_bytes = batch.icode_encode()
  let decoded_req = @wire.CallLi::icode_decode(req_bytes)
  ignore(decoded_req)
}

// קידוד וסיור זורם במסגרות התגובה
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## תיאור הממשק

### בקשות מקובצות והרחבות

- `CallLi(id_li, func_li, arg_li, extra_li?)`: תיאור קריאה מקובצת הנשלחת בבקשת HTTP יחידה; תומך באימות תקינות הפרמטרים באמצעות `icode_encode()`, `icode_decode(bytes, limit?)` ו־`check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: עומס מורחב המצורף לכל הבקשות שבמקבץ; השדות הם `kind` ו־`data`
- `ExtraKind`: אשכול סוגי ההרחבה; כרגע כולל `CaptchaAnswer` ושיטת המרה `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: קבוע בתים לסוג ההרחבה של תשובת קוד האימות
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: הגבולות המוגדרים מראש לקריאות במקבץ יחיד, לאורך פרמטר יחיד ולגודל גוף הבקשה הכולל

### מסגרות תגובה ומכונת מצב

- `Frame(call_id, state, payload)`: מבנה מסגרת תגובת RPC יחידה, בפורמט `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: קידוד ל־`Bytes` או כתיבה ישירה ונמשכת ל־`@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: פירוק מסגרת יחידה מתוך מיקום נתון או יצירת פלחה ללא העתקה של העומס; מחזירים את מיקום המסגרת הבאה
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: פירוק כל מסגרות התגובה או סיור בהן באמצעות קריאה חוזרת לכל מסגרת (הסיור מסתיים מוקדם אם הקריאה החוזרת מחזירה `false`)
- `State`: אשכול מצבי המסגרת, הכולל `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal` ו־`MiddlewareErr`; מספק את `to_byte()`, `from_byte(b)` ו־`is_terminal()`
- `FrameError`: סוגי שגיאות בפירוק מסגרת, הכוללים `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` ו־`message()`
