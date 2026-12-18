# hix/captcha

תווך אמצעי לקפצ'ה מבוסס לחיצה ושילוב פרוטוקול חוט עבור שרת ה-RPC של `hix`.

לאחר התקנת תווך האמצעי של מסלולי HTTP, מטפל אוטומטית בשליחת שאלות דרך `POST /captcha`. כאשר פונקציית טיפול ב-RPC קוראת ל-`extract_captcha`, מפענח את קואורדינטות הלחיצה של המשתמש מעומס מורחב של בקשה מקובצת, קורא לאימות תת-רשתי, ובמקרה של כישלון או היעדר — שולח אוטומטית שאלה חדשה וסיירת מצב `Captcha`.

מנוע קפצ'ה תת-רשתי מבוסס חלקיקים — ראו [captcha](https://github.com/anydb-run/api/tree/main/captcha); אחסון זרעים חסר-מצב המבוסס על Valkey/Redis — ראו [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## דוגמת שימוש

הקפאה ב-`moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

התקנת תווך אמצעי לקפצ'ה והפקת אימות בנקודת קצה RPC מוגנת:

```moonbit
// יצירת מופע תת-רשתי של קפצ'ה והתקנת תווך האמצעי (ברירת מחדל: הקשבה ל-POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// קריאה לפענח בתוך ממשק RPC הדורש אימות אדם-מכונה
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## תיאור ממשק

### תווך אמצעי ופענח

- `DEFAULT_CAPTCHA_PATH`: מסלול ברירת המחדל לגניאת אתגר `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: מספר הבתים המרבי המותר לעומס מורחב של תשובת לחיצה
- `CaptchaLayer(cap, path?)`: מיישם `@srv.Layer`, תופס `POST <path>`, מחזיר אתגר מקודד ב-`icode` ומגדיר `Cache-Control: no-store`; במקביל מזין ל-RPC העוקב את שירות האימות התת-רשתי
- `Captcha()`: סוג סימון להצלחת אימות קפצ'ה
- `extract_captcha(ctx)`: מפענח את תשובת הלחיצה מ-`ctx.captcha_answer()` ומאמת אותה (אימות חד-פעמי לכל מקבץ); אם חסרה או האימות נכשל — יוצר אתגר חדש ומשליך `Status(Captcha, ...)` עם עומס מקודד

### פרוטוקול חוט ועזרי קידוד

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: סוג אריזה לזרע קפצ'ה באורך קבוע של 16 בתים
- `WireKind` / `WireRound` / `WireChallenge`: מבני פרוטוקול חוט של אתגר התואמים ל-`Captcha.hix` של הממשק הקדמי, עם תמיכה ב-`icode_encode()` וב-`icode_decode(bytes, limit?)`
- `ClickAnswer`: מבנה תשובה הנשלח מהממשק הקדמי, הכולל `seed` ומערך קואורדינטות `clicks`
- `encode_challenge(ch)`: ממיר `@captcha.Challenge` ל-`WireChallenge` ומקודד אותו לבתים
- `decode_click_answer(bytes)`: מפענח את תשובת הלקוח ומחזיר `(seed, Array[@captcha.Click])`
