# lb

ספריית אלגוריתמים ל־load balancing ו־exponential backoff המיושמת לחלוטין ב־MoonBit, ללא תלויות חיצוניות, עם תמיכה ביעדי Native, Wasm-GC, Wasm ו־JS.

הפקת אלגוריתמים ל־smooth weighted round-robin, shuffle אקראי אחיד ובמשקולות, ו־truncated exponential backoff עם jitter, ללא תלות בשעון מערכת או במקור אקראיות, להקלת בדיקות יחידה דטרמיניסטיות וריבוי שימוש בין־פלטפורמות.

## דוגמאות שימוש

רישום ב־`moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

הגדרת exponential backoff ומתזמן smooth weighted round-robin:

```moonbit
// חישוב ה־delay של reconnect ל־attempt הנוכחי, מוגבל בגבול העליון ומיישם אסטרטגיית jitter
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// יצירת מתזמן smooth weighted round-robin לפי משקולות
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// חישוב סדר failover של פרוסת צמתים מועמדים in-place
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## אלגוריתמים ותכונות

- `Swrr` במשקולות צמתים שווים עושה שימוש במסלול מהיר של round-robin בסמן בזמן קבוע; במשקולות לא־שוויות שומר על פיזור חלק, וממנע bursts עוקבים בצמתים במשקל גבוה
- `Swrr::order_subset`, `uniform_shuffle` ו־`weighted_shuffle` תומכים כולם בהידור מחדש in-place על בסיס טווח אינדקסים, ללא האלוקציה של פרוסות נוספות
- `Backoff::delay_ms` משתמש באריתמטיקת bits לחיתוך הגבול העליון ובאריתמטיקת `Int64` למניעת overflow בהזזה, תומך ב־jitter של `None`, `Full` ו־`Equal`

## תיאור ממשק

### התרעה מעריכית מקוצצת

- `Jitter`: enum של מצבי jitter (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: יצירת הגדרה וחישוב מספר המילי־שניות של backoff

### smooth weighted round-robin ו־shuffle

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: יצירה ואפסת מצב מתזמן
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: בחירת הצום הבא או סידור סדר עדיפויות לפרוסת צמתים מועמדים
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: shuffle אחיד ובמשקולות ללא החזרה

### סוגי שגיאות

- `LbError`: כולל `InvalidBackoff` ו־`InvalidWeights`, מספק שיטת `message()`

הקוד המקורית והבדיקות ראו [lb](https://github.com/anydb-run/api/tree/main/lb).
