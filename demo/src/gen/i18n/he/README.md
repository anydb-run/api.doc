# demo/app/gen

חבילת דבק אוטומטית ליצירת הפצת מסלולי RPC וקידוד/פירוק פרמטרים עבור יישום הדוגמה, שנוצרה על ידי [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen). אין לערוך ידנית.

מרכזת את כל הפונקציות האסינכרוניות הציבוריות מ-[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) ומ-[demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), ומספקת קבועים יציבים של מזהי פונקציות מספרים, מתאמי נקודות קצה לצד השרת ופונקציות התקנה בלחיצה אחת.

## יצירה מחדש

לאחר שינוי הגדרות הממשק תחת `demo/app/api`, הפעילו את יוצר הקוד כדי לעדכן חבילה זו ואת ההצהרות בצד הלקוח:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## יצוא ממשקים

- `mount(router, cfg?)`: מתקינה את המסלולים `PUT /todo` ו-`PUT /probe` על `@srv.Router` ומחזירה את הנתב.
- `todo_service(cfg?)` / `probe_service(cfg?)`: בונה בהתאמה את מופעי `@core.RpcService` של כל קבוצה.
- `TodoHandler` / `ProbeHandler`: מיישמת את סוגי המפצים הסטטיים של `@core.RpcHandler`.
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: קבועי מזהי פונקציה מסוג `UInt32` עבור כל פונקציה מרוחקת.
