# icode/lib

ספריית הליבה של MoonBit לטעינה ופירוק סדרתיים בינאריים בצורת עמודות, המיועדת לשני יעדים: Native (LLVM) ו-Wasm-GC.

שדות מאותו סוג מאוגדים מחדש ונדחסים לפי עמודות, תוך איזון בין נפח קטן לבין יבול גבוה, ובהתאמה לפרוטוקול הסדרה little-endian של `icode` בגרסת Rust.

## הערכת ביצועים

${ ./bench.md }

## דוגמאות להתקנה ולשימוש

התקנת תלותים וכלי יצירת קוד:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

ייבאו את סביבת הרצה ב-`moon.pkg` (`#icode.*` שייך למרחב השמות של מאפייני הכלים החיצוניים של MoonBit, ללא התראות מהמקומפלייר):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

הוסיפו את התווית `#icode._` למבנה או לאנייה, הרצו את `icode-gen` ליצירת קוד הקידוד/פירוק `*.icode.mbt` וקראו בו ישירות:

```moonbit
// קידוד ופירוק ישירים
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// שימוש חוזר במעטפת הפלט לצמצום הקצאת זיכרון
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// הגדרת גבול מותאם אישית לאורך הפירוק (למניעת קלט זדוני ומעוות)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## ממשקים מרכזיים

- `encode`: מטעין ערך שמיישם את `Encode` לזרם בתים דטרמיניסטי בסדר little-endian
- `encode_with_out`: מטעין תוך שימוש חוזר במעטפת `Out`
- `decode`: פורק ערך שמיישם את `Decode` תוך שימוש בגבול המובנה; במקרה של כשל זורק `IcodeError`
- `decode_with_limit`: פורק תוך שימוש בגבול מותאם אישית לאורך העמודות
- `Out::new` / `Out::clear`: יצירה ואיפוס של מעטפת קידוד לשימוש חוזר
- `IcodeError`: אניית שגיאות לפירוק (כולל חריגת גבולות, קידוד מעוות, כשל באימות UTF-8, מפתח כפול וכדומה)
