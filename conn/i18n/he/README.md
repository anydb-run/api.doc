# conn

מנוע חיבור תת-רשתי משותף בין PostgreSQL ל-Valkey, המספק צינורות Leader-Follower דו-כיווניים עם מיזוג מיקרו-חבילות, מאגר מטמון חיבורים עם יצירה בודדת לפי מפתח, ומאגר חיבורים עם סמלונים בעלי גבול.

קריאה וכתיבה דו-כיוונית על סוקטים, מיזוג כתיבה אסינכרונית, שליחה בלוחית באמצעות `@rt.pause()`, פיענוח והפצת תגובות ב-Leader-Follower, ביטול מקביל ודילוג, ושליטה בלעדית בעסקאות — כל אלה מרוכזים באותה חבילה, כך שלקוחות הפרוטוקול בשכבה העליונה מתמקדים בניתוח מסגרות ובשכבת המשמעות. מטמון הקריאה הזורם והמחליק `ReadBuf` נמצא ב-[buf](https://github.com/anydb-run/api/tree/main/buf).

## דוגמת שימוש

הוסיפו ב-`moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

בנה צינור דו-כיווני כללי על בסיס שכבת התמסורת ומתאם קידוד-פיענוח של הפרוטוקול, וחזור בהשגת חיבורים לפי כתובת הצומת במאגר החיבורים:

```moonbit
// התאמת זרמי מסגרות הבקשות והתגובות באמצעות Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// ביצוע מקביל דו-כיווני, עם מיזוג מיקרו-חבילות אוטומטי פנימי של כתיבות בקשות סמוכות
let reply = pipe.execute(wire_bytes, req)

// מטמון חיבורים לפי כתובת; יצירת החיבור המקביל הראשון מומזגה אוטומטית לפעולה בודדת
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## תכנון וביצועים

- מיזוג כתיבה במיקרו-חבילות: תחת הדלת הדדית של הכתיבה, מוטמנות תחילה המסגרות המיועדות לשליחה, ולאחר מכן `@rt.pause()` מוותר על פיסת התזמון הנוכחית של המשימה הזעירה. כך נצורפים המסרים שהוגשו על-ידי הקורטינות המקבילות באותו מחזור לכתיבה יחידה; הגבול העליון מוגבל על-ידי `WRITE_COALESCE_LIMIT`, מה שמפחית קריאות מערכת והילך-שבה עם רצף הפעלה בשולי הזמן
- התכנסות קריאה ב-Leader-Follower: בכל רגע נתון רק קורטינת מובילה אחת קוראת את זרם התמסורת, ומעבירה תורם את המסר לבקשה הראשונה בתור או מדלגת על בקשות שבוטלו. לפני השלמה או יציאה, היא מעירה את המתנה הבא, בכדי למנוע התחרות בין קוראים מקבילים והסטה של הצינור
- שליטה בלעדית בעסקאות: `with_exclusive` חוסם בקשות מקבילות רגילות נוספות עד שהעסקה או הפעולה המאוגדת תתכנס, וממנע כתיבות של קורטינות אחרות מלהיטמע בזרם העסקה

## הסבר על הממשקים

### מתאמי פרוטוקול וצינורות דו-כיווניים

- `Codec[Req, Resp]` ו-`StepResult[Resp]`: באמצעות `feed`, `step` ו-`on_fatal` מופרד קלט בינארי מקוטע מהחלטה על השלמת הבקשה; `StepResult` כולל `NeedMore`, `Done(Resp)`, `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: יוצר צינור חיבור דו-כיווני
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: מגיש נתחי בתים או כותב ישירות ל-`@buf.ByteBuf` משותף וממתין לתגובה
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: שליטה בלעדית בעסקאות, שאיבה ודחיפת מסגרות בצעד יחיד, והמתנה עד שטור הכתיבה יהיה פנוי
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: שאילתות מצב של הצינור והתכנסות בפני תקלות

### מאגר חיבורים וסיווג שגיאות

- `Pool(is_closed~, close_conn~, closed_error~)`: מאגר חיבורים עם יצירה בודדת לפי מפתח, המספק `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()`, `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: מאגר חיבורים בעל גבול המבוסס על סמלונים, התומך בבדיקת בריאות בעת החזרה, וב-`with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()`, `close()`
- `classify_error(err)` ו-`ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): מסווגים שגיאות תת-רשתיות לקטגוריות שגיאה אחידות

הקוד המקור והבדיקות נמצאים ב-[conn](https://github.com/anydb-run/api/tree/main/conn).
