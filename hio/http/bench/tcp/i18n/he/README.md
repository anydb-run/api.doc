# http/bench/tcp

מדד השוואת רוחב פס של שרת TCP loopback ב־HTTP/1.1 — תחת עומס מקבילי על חיבור loopback מקומי, משווים את ביצועי השרת של [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) הפנימי מול `moonbitlang/core/async/http` הרשמי.

למדד זעיר ברמת הזיכרון ראו [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## אופן ההפעלה

מדד זה תומך ביעד Native בלבד; ניתן להריץ אותו ישירות או להפיק השוואת רוחב פס באמצעות סקריפט סיכום:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## פריטי הבדיקה

- `tcp_get_c1_300`: בקשות רצופות של `GET /health` דרך חיבור מתמשך יחיד
- `tcp_get_c16_1600`: בקשות `GET /health` דרך חיבורים מתמשכים מקבילים
- `tcp_put128_c16_1600`: בקשות הדהוד `PUT /echo` עם מטען של 128 בתים דרך חיבורים מתמשכים מקבילים
