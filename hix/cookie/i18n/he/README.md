# hix/cookie

מתאם לחתימת כיתובי Cookie לרע"מ ללא־מצב (שם ברירת מחדל `i`), להארכת תוקף אוטומטית ולהוצאת זהות משתמש אסינכרונית.

כל מזהה רע"מ מקודד כמחרוזת base64url בת 26 תווים, המורכבת מ־16 בתים של אקראיות קריפטוגרפית ו־3 בתים של ימי חתימה. בביקור הראשון מוצב כיתוב `HttpOnly` ארוך־טווח באופן אוטומטי, ובגילוי מרווח ההארכה מתבצעת הארכה גלגלית אוטומטית, תוך תמיכה בטעינה עצלנית של מזהה סשן משתמש לפי דרישה.

להשגת חילוץ אוטומטי של דומין רישום eTLD+1 בהתבסס על רשימת הספיקס הציבורית לשיתוף Cookie בין תת־דומינים, יש לשלב יחד עם [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## דוגמאות שימוש

הוספה ל־`moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

הגדרת המתאם והוצאת זהות הרע"מ והמשתמש בפונקציית עיבוד RPC:

```moonbit
// בניית מתאם עם קליאת חזרה לחיפוש זהות משתמש
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // החזרת 0UL מציינת אורח; ערך שונה מ־0 מציינת מזהה משתמש מחובר
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// הוצאה לפי דרישה בפונקציית עיבוד RPC (תוצאות מאוחסנות במטמון אוטומטי באותה אצווה)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## תיאור ממשק

### מתאם ומדיניות דומיין

- `CookieI()`: בניית מתאם ברירת מחדל לכיתובי רע"מ (שם `"i"`, דומיין נוכחי בלבד, הארכת תוקף תוך 12 ימים בברירת מחדל)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: בנייה והצמדת קליאת חזרה להחלפת זהות משתמש אסינכרונית; האחרון מקבל נוסף `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: הגדרת שם כיתוב, מדיניות דומיין, תכונת `Secure` והאם לסמוך על `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: הגדרת מרווח הארכה ומקור שעון
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: הגדרה או החלפת מחליף זהות משתמש אסינכרוני עבור מופע קיים
- `CookieI::wrap(next)`: יישום של `@srv.Layer`, הזרקת מזהה רע"מ וקליאת חזרה לחיפוש לתכונות הבקשה וכתיבת `Set-Cookie` לפי דרישה
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: הגדרת מדיניות `Domain` מסוג Host-Only, דומיין קבוע, או חלף מותאם אישית

### הוצאת זהות וסוגי נתונים

- `extract_device(ctx)`: הוצאת `DeviceId` של האצווה הנוכחית; אם לא הוצמד מתאם – יוצר מזהה חדש זמני
- `extract_guest_uid(ctx)`: הקלה על קליאת החזרה המוגדרת להוצאת `GuestUid` (לא מחובר = `0`), עם שיתוף מטמון באצווה עם `extract_uid`
- `extract_uid(ctx)`: הוצאת `Uid` של משתמש מחובר; אם החיפוש מנחה `0` – מעלה שגיאת מצב `NeedSignin`
- `DeviceId`: מספק `to_bytes()`, `to_base64()` (מפתח נתיב בת 22 תווים), `is_new()` ו־`is_renewed()`
- `Uid` / `GuestUid`: סוגי עטיפה לזהות משתמש, מתן ערך `UInt64` דרך `val()`
- `CookieError`: שגיאות אימות הגדרה, כולל `BadDomain`, `BadName` ו־`message()`

### עזרי קידוד וקבועים

- `b64url_encode(data)` / `b64url_decode(str)`: קידוד ופיענוח base64url ללא ריפוי
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: פונקציות עזר להנחיית דומיין ובדיקת תולדות
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: קבועים לשם כיתוב ברירת מחדל, שניות הארכה ברירת מחדל, אורך מזהה רע"מ בבתים וספי תוקף מרבי
