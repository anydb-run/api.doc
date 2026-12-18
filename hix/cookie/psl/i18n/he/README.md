# hix/cookie/psl

ניתוח דומיינים רשומים על בסיס רשימת הסיומות הציבוריות והרחבה של מדיניות דומייני הקוביות.

באמצעות מאגר כללים מובנה, מסיר סיומות ציבוריות רב־שכבתיות ובודק יציאות וסימנים בלתי חוקיים, ומספק למסד [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) מדיניות `CookieDomain` המאפשרת שיתוף אוטומטי של קוביות בין תת־דומיינים.

## דוגמה לשימוש

הוספה ל־`moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

חלצו אוטומטית את הדומיין הרשום מהבקשה ושיתפו את קוביית המכשיר:

```moonbit
// הגדירו אוטומטית את Cookie Domain של api.example.com.cn ל־example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// ניתחו ובודקו בנפרד את הדומיין הרשום
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## תיאור הממשק

- `auto_tld()`: מחזירה מדיניות `@cookie.CookieDomain` המחשבת דינמית את eTLD+1 של הדומיין הרשום לפי דומיין הבקשה; במקרה של דומיין בסימן יחיד, כתובת IP או סיומת ציבורית בלבד, היא חוזרת למצב Host-Only
- `fixed(domain)`: בודקת אם הקלט הוא דומיין רשום חוקי שאינו סיומת ציבורית; אם הבדיקה עוברת, היא יוצרת `@cookie.CookieDomain` קבוע, ואחרת זורקת `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: מנתחת את eTLD+1 המתאים לשם המארח המותאם (לאחר הסרת יציאות, נקודה בסוף והמרה לאותיות קטנות); אם הקלט הוא כתובת IP, localhost, סיומת ציבורית בלבד או בעל תחביר בלתי חוקי, היא מחזירה `None`
