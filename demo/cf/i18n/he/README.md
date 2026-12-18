# demo/cf

דוגמת backend המבוססת על [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) להרצת RPC בינארי וממשק קוד אימות על Cloudflare Workers Wasm-GC, ולזיהוי נודות PostgreSQL ו-Valkey באמצעות `cloudflare:sockets` (ללא אירוח קבצים סטטיים).

בקשות דינמיות עוברות דרך גשר callback לא-JSPI לתהליכי משנה של MoonBit, תוך התאמת ניתוב עסקי זהה לנקודת הכניסה המקורית והחלפה בתקלה בין נודות מרובות.

לתפעול front-end משולב (למשל `Captcha.hix`) יש להריץ `bun dev` בתוך `~/rs/any/webc`, בשילוב עם `bun demo/cf/dev.js` המשמיעה כברירת מחדל על פורט `18762`.

## ארכיטקטורה ושימוש חוזר

- ספריית התאמת בדיקות חוצת-יעדים [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): עוטפת את ניתוח `PG_URL` ו-`VK_URL` ואת לוגיקת הבדיקה של צמתים מרובים, לשימוש משותף של הדוגמה הזו ו-[demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- דבק הכניסה [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): בעת אתחול המודול רושם את `@cf_sock.init_cf_sockets()`, `@demo_db.register()` ומפעל הניתוב, ומייצא למארח את `cf_on` ו-`http_start`
- נקודת כניסת גשר הסקט [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): הצמדת `cloudflare:sockets` על בסיס גשר HTTP טהור, עם העברת בקשות ישירות לשכבת הגשר על ידי [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js)
- סקריפטים משותפים ועזרי בדיקה: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) אחראי לקידוד ופענוח מסגרות בינאריות ולניתוח מזהי פונקציות, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) מרכיב את ספריית ההפעלה של `workerd`, ו-[tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) מספק שירותי סימולציה מקומיים

## אופטימיזציית ביצועים ונפח

- הוראות SIMD128 משובצות: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) מפעיל את [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) ביעדים `wasm` ו-`wasm-gc`, ומאיץ חיפוש בתים במאגר באמצעות הוראות וקטוריות של `@simd`
- הגדרות אופטימיזציה מאוחדות: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) ו-[tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) מתחזקים את מכלול התכונות הנתמכות ב-Cloudflare Workers, ו-[wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) ו-[wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) מפעילים אותן כברירת מחדל
- איזון בין חיתוך בגרסת השחרור לבין ניפוי באגים: בניית Release מפעילה את `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` ו-`--strip-*` להסרת מקטעי ניפוי; בניית Debug משתמשת ב-`-O1 -g` לשימור סמלי ניפוי, והסקריפטים תומכים בעקיפת רמת האופטימיזציה באמצעות `--opt`
- אופטימיזציית מחרוזות בשלב הקישור: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) מפעיל את `use-js-builtin-string` ואת `imported-string-constants`, ובשילוב עם `wasm_esm_integration_builtins` מקטין את נפח גשר המחרוזות

## הסבר התצורה

- שם ה-Worker היעד: מייצאים את `CF_NAME` מהקובץ המקומי `demo/cf/conf/cf/CF.js`, או עוקפים אותו באמצעות משתנה הסביבה `CF_WORKER_NAME`; אם לא הוגדר, חוזרים אל [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- אישורי הממשק: מייצאים את `CF_TOKEN` ו-`CF_ID` מהקובץ `~/.config/token/cf.js`
- זיהוי מסד נתונים ומטמון: הגדירו את `PG_URL` ו-`VK_URL` בקובץ `demo/cf/conf/cf/env.js` או במשתני סביבה. עבור מספר צמתים שווים ערך, הפרדו ביניהם בפסיק באנגלית. [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) יזהה אותם כ-`secret_text` להעלאה וקישור.

```sh
# דוגמה למחרוזת חיבור רב-צמתית
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## הרצה ופריסה

```sh
# הרצת בדיקת קצה-לקצה המכסה את demo/native ו-demo/cf (אימות SIMD128, RPC, קוד אימות והחלפת תקלה)
bun test ./demo/test.js

# הפעלת שירות workerd פיתוח מקומי (ברירת מחדל: האזנה על http://127.0.0.1:18762)
bun demo/cf/dev.js

# בניית התוצרים ברמות אופטימיזציה Debug ו-Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# אריזה, אופטימיזציה, העלאה ופריסה ל-Cloudflare Workers והרצת בדיקות מקוונות
bun demo/cf/dist.js
```
