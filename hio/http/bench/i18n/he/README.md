# http/bench

רכיבי בסיס של פרוטוקול HTTP, צינור תוכנות ביניים וסט מיקרו-בנצ'מרק לשירותי פייפליין HTTP/1.1, המודד את זמני ניתוח כותרות בקשה, הפצת נתיבים וטיפול בחיבורי צינור זיכרון.

מכסה את [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) ו-[http/h1](https://github.com/anydb-run/api/tree/main/http/h1); להשוואה אמיתית על TCP במעגל סגור ראו [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## אופן הפעלה

הפעלת מיקרו-בנצ'מרק HTTP ברמת זיכרון בסביבת Native או Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

הפעלה בלחיצה אחת של מיקרו-בנצ'מרק Native ו-Wasm-GC יחד עם מבחן ביקורת TCP במעגל סגור:

```bash
bun ./http/bench/script/run.js
```

## פריטי הערכה

- `headers_get_set_64`: פעולות query, set ו-delete ל-`Headers` ללא הבחנה באותיות גדולות/קטנות
- `cookie_get_multi_64`: `@base.cookie_get` חולט שדה מוגדר מכותרת בקשת `Cookie` המכילה מספר זוגות מפתח-ערך
- `router_mw_put_16`: הפצת נתיב `PUT` דרך ערימת תוכנות הביניים `Cors`, `RealIp` ו-`TraceLog` ב-`Router`
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` מטפל בבקשות HTTP/1.1 מסוג `GET` ו-`PUT` באמצעות פייפליין על צינור זיכרון
