# demo/app

חבילת הרכבת הניתוב המרכזית של יישום דוגמה מסוג Full-Stack חוצה־יעדים, התומכת בהרצה ב־Native וב־Cloudflare Workers.

משלבת את שירותי ה־RPC ‏`/todo` ו־`/probe` שהופקו במחולל הקוד, את נקודת הקצה לבדיקת תקינות `/health`, קפצ'ה מבוססת לחיצה, עוגיית מכשיר, הגבלת גודל גוף הבקשה, CORS, זיהוי כתובת ה־IP האמיתית ורכיבי Middleware לתיעוד מעקב.

הגדרות ממשקי הדוגמה מופיעות ב־[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) וב־[demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), והקוד שנוצר מופיע ב־[demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## דוגמה לשימוש

יש לייבא ב־`moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

בנו את שירות הניתוב וחברו אותו לשרת ה־HTTP המארח:

```moonbit
// בונים מופע שירות באמצעות אחסון קפצ'ה בזיכרון כברירת מחדל
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// או מעבירים במפורש אחסון קפצ'ה מותאם אישית (לדוגמה @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

הריצו בדיקות אינטגרציה מקצה לקצה כדי לאמת את בדיקת התקינות, את הקפצ'ה, את RPC באצווה, את הדחיפה הזורמת ואת ממשק הבדיקה:

```bash
moon test demo/app
```

## תיאור הממשקים

- `DEFAULT_BODY_LIMIT`: מגבלת ברירת המחדל על גודל גוף הבקשה בבתים, קבועה ל־1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: בונה `@srv.Service` מלא באמצעות אחסון קפצ'ה בזיכרון; אם לא סופק ערך salt באורך תקין, נוצר ערך אקראי באופן אוטומטי
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: בונה שירות ניתוב באמצעות כל מנגנון אחסון המממש את `@captcha.Store`, ומחבר לפי הסדר את בדיקת התקינות, את נתיבי ה־RPC שנוצרו ואת `CaptchaLayer`, ‏`CookieI`, ‏`BodyLimit`, ‏`Cors`, ‏`RealIp` ו־`TraceLog`
- `reset_demo_state()`: מאפס את מצב אחסון המשימות בזיכרון של הדוגמה (לצורך בידוד בדיקות)
