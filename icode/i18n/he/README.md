# anydb/icode

ספריית סריאליזציה ופרסור בינארית עמודית של MoonBit המיועדת ליעדים כפולים Native (LLVM) ו-Wasm-GC, תואמת תעודית לפרוטוקול כבל little-endian עם `icode` בגרסת Rust ועם `@i18n.site/icode` בגרסת JS.

שדות מאותו סוג ממוינים מחדש לפי עמודה, בשילוב דחיסת בתים, תיקון חריגות PFOR, מילון מחרוזות פרוס-לקטעים וערוצי v128 SIMD / סקלריים — מאזן תפוקה גבוהה ונפח קידוד נמוך.

## התקנה והגדרה

הוסף תלות ריצה במיזם והתקן את כלי שורת הפקודה ליצירת הקוד:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

הגדרו את `moon.pkg` בתיקיית החבילה שבה נדרש קידוד ופענוח (באמצעות מרחב השמות `#icode.*` של מאפייני הכלים החיצוניים של MoonBit; הממסר אינו מוציא אזהרות כלל, ולכן אין צורך לכבות אזהרות):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## התחלה מהירה

סמנו על המבנה או על האנימציה `#icode._` (או סמנו בנפרד `#icode.encode` / `#icode.decode`):

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

הרץ את `icode-gen` כדי ליצור קוד קידוד/פיעוד `*.icode.mbt` באותה תיקייה (במצב בדיקת CI משתמשים ב-`icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

סדרן או פשרן ישירות בקוד העסקי:

```moonbit
// קידוד ופיעוד ישיר
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// שימוש חוזר בזיכרון ייצור להפחתת האלות זיכרון
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// הגבלת אורך פיעוד מותאמת אישית (הגנה מפני כניסה פגומה רשענית)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## התארגנות המודולים

- `anydb/icode/lib`: זמן-ריצה בינארי עמודי ליבה (`Encode`, `Decode`, `Out`, `IcodeError`, מפענחי דחיסה SIMD וסקלריים)
- `anydb/icode/ast`: ספריית ניתוח תחביר ויצירת קוד `#icode.*` המבוססת על `moonbitlang/parser`
- `anydb/icode/icode-gen`: כלי יצירת קוד נפרד להרצה `icode-gen`, סורק קוד מקור ומייצר `*.icode.mbt`

## הערכת ביצועים

על פיה ארבע קבוצות בסיס — `log`, `mesh`, `minecraft_savedata`, `mk48` — בהשוואה בין `moonbitlang/protobuf` הרשמי ל-`@json` בסביבות Native (Apple M2 Max) ו-Wasm-GC (moonrun release):

- בהשוואה ל־`moonbitlang/protobuf`: עלייה בממוצע הגאומטרי של תפוקת הסריאליזציה בשני היעדים ב־16.5x (Native 31.0x, Wasm-GC 8.8x), עלייה בתפוקת הד־סריאליזציה ב־10.8x (Native 8.9x, Wasm-GC 13.0x), הפחתת גודל המקור ב־57.5%
- בהשוואה ל־`core/json`: עלייה בממוצע הגאומטרי של תפוקת הסריאליזציה בשני היעדים ב־23.6x (Native 33.1x, Wasm-GC 16.8x), עלייה בתפוקת הד־סריאליזציה ב־28.8x (Native 26.7x, Wasm-GC 31.1x), הפחתת גודל המקור ב־87.6%

![השוואת תפוקת הסריאליזציה והד־סריאליזציה של MoonBit (Native ו־Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![השוואת נפח קידוד של MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
