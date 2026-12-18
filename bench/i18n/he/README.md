# bench

ספריית עזר למיקרו־בנצ'מרק של ביצועים, שותפת בין חביות משנה, המספקת מד־זמן חציוני אדפטיבי, בונה נתוני בדיקה דטרמיניסטיים וכלי פורמט JSON להצגת מדדים; תומכת יעדים Native, Wasm, Wasm-GC ו־JS.

## דוגמת שימוש

השקה ב־`moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

שימוש במד־זמן חציוני אדפטיבי למדידת משך זמן ליבות סנכרוניים ואסינכרוניים, והצגת מדדים מבניים אחידים:

```moonbit
// הכנת פרוסים קלט דטרמיניסטיים והרצת מדידת מיקרו־בנצ'מרק אדפטיבית
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// ייצוא מדדי JSON בפורמט תפוקת בייטים
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## תיאור ממשק

### מדידת חציון אדפטיבית

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: כיול מספר איטרציות באמצעות התאמנות יחידה או תקציב זמן, ומחזיר `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: מדידת משך החציון במיקרו־שניות לכל מחזור עבור עומסים אסינכרוניים

### נתונים דטרמיניסטיים ומדדי JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: יצירת רצפי בייטים פסו־אקראיים חוזרים מבחינת בנצ'מרקים
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: בניית אובייקטי JSON לתוצאות בנצ'מרק סטנדרטיות

קוד המקור והבדיקות נמצאים ב־[bench](https://atomgit.com/anydb/api/tree/main/bench).
