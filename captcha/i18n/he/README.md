# captcha

ספרייה ליצירה ולאימות קודי אימות באמצעות נקודות חלקיקים זוהרים, התומכת במטרות Native, Wasm, Wasm-GC ו-JS.

תמונת האתגר מוצגת כאנימציית WebP דינמית; בקוד הפנימי נעשה שימוש ב-[webp](https://github.com/anydb-run/api/tree/main/webp) לקידוד אנימציה עם אובדן, וב-[blake3](https://github.com/anydb-run/api/tree/main/blake3) להפקה דטרמיניסטית של מפתח בשילוב זרם אקראי מזויף של WyRand, כדי להבטיח שהאזורים החסרי-מצב יתנו תוצאות זהות לאלה של המימוש ב-Rust, קואורדינטה אחר קואורדינטה.

## דוגמאות שימוש

הוספה במודול `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

יצירת קוד האימות, הצגת הוראות אינטראקטיביות, שמירה אסינכרונית ואימות לחיצות המשתמש:

```moonbit
// גישה כפונקציה טהורה ללא I/O (מתאימה למקרים שבהם המארח שולט באחסון האסינכרוני)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// המארח כותב את ה-seed לאחסון באופן אסינכרוני, מוחק אותו באטומיות בעת האימות ואז בודק את קואורדינטות הלחיצה
@captcha.verify_clicks(cfg, salt, seed, clicks)

// גישה באמצעות Store אסינכרוני (תומך בהשהיית קורוטינה לחיבור לאחסון האחורי)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// יצירת האתגר וכתיבה אסינכרונית ל-store (עם זמן פג תוקף ברמת שניות ttl_s~)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips מכיל גרפיקת SVG מסודרת, ו-ch.rounds[0].webp מכיל זרם בתים של WebP דינמי

// בעת האימות מופעל del(seed) אטומי לצריכה, וה-seed מבוטל לאחר האימות
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

שימוש בפונקציות נפרדות לחישוב אזורי פגיעה או ליצירת אתגר במחזור בודד:

```moonbit
// חישוב נקודות האימות בלבד, ללא הצגת תמונה
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// הצגה נפרדת של גרפיקה אינטראקטיבית ושל WebP דינמי למחזור מסוים
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## תיעוד הממשקים

### חוזה האחסון האסינכרוני

- `Store`: מאפיין אחסון אסינכרוני לקורוטינות עבור מצב אתגר חד-פעמי, הכולל `async fn put(Self, Bytes, ttl_s~ : Int32)` (כתיבת seed וזמן פג תוקף ברמת שניות) וכן `async fn del(Self, Bytes) -> Bool` (מחיקה אטומית והחזרת ערך המציין אם ה-seed תקף)
- מימוש ייחוס של `Store` בזיכרון-ממופה, התומך ברף מרבי של פריטים ובקריאת שעון מותאמת אישית

### נקודות כניסה ליצירה ואימות

- `Config` / `Config::default()` – קובע את רוחב וגובה הבד, איכות הקידוד, מועד פג תוקף, מספר הסיבובים וסבולות הפגיעה
- פונקציה טהורה ללא I/O, היוצרת `Challenge` הכולל את כל הסיבובים
- פונקציה טהורה ללא I/O, המאמתת קואורדינטות לחיצות ומצב פגיעה בתחום עגול ללא הקצאה נוספת
- מקשר מלח פריסה `salt`, תצורה אופציונלית `Config` ומנגנון אחסון, ומאמת את הפרמטרים
- `Captcha::create_with_seed(seed)` – יוצר `Challenge` באופן אסינכרוני וכותב אותו ל־`store` באמצעות `put(seed, ttl_s~)`
- מפעיל קריאת צריכה אטומית של `del(seed)` ומאמת את קואורדינטות הלחיצות
- מחזירים על־פי אלגוריתם פריסה דטרמיניסטי את כל ה־`Target` (מרכז ורדיוס פגיעה) וקובעים אם הקואורדינטות פוגעות
- משרטט באופן עצמאי תמונת `Round` של סיבוב יחיד ורמז SVG

### קבועים ושגיאות

- `SALT_LEN`、`SEED_LEN`、`DEFAULT_TTL_S`、`DEFAULT_MAX_SEEDS`、`MAX_ROUND` – מגבלות על אורך מלח, אורך זרע, זמן תוקף ברירת מחדל, מספר הזרעים המאוחסן המרבי בברירת מחדל ומספר הסיבובים המרבי
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)` — מספק שיטת `message()`

## עיצוב ארכיטקטורה

- הפקה קריפטוגרפית דטרמיניסטית: שימוש ב־`hash_uint64_block` מ־[blake3](https://github.com/anydb-run/api/tree/main/blake3) להפקת זרעים ללא הקצאה בתוך רשמים סקלריים, בשילוב עם `WyRand` להבטחת עקביות קואורדינטות פגיעה בין מנגנונים שונים
- רקע אור־שמיים ועיבוד גושתי של חלקיקים: חלוקת החלקיקים מבוססת מערך־מבנים עם רכיבי פאזה של סינוס וקוסינוס מחושבים מראש; מנגנון Native מאיץ באמצעות הרחבות C/SIMD את ציור אור־השמיים ואת מיזוג כתמי אור ללא ענף ב־ARM64 NEON ו־x86_64 AVX2; יתר המנגנונים מפעילים מסלול סקלרי או SWAR ומסלקים טווחים בלתי־נראים לפי תיבת היקף

## הערכת ביצועים

${ ./bench.md }

תוכנית הבנצ'מרק ותצורת ניתוח הזמנים מופיעות ב־[captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench).
