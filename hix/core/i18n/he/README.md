# hix/core

`hix` הוא רץ' הליבה של RPC בצד השרת, האחראי לפענוח בקשות מקובצות, לתזמון מקביל של קריאות משנה ולכתיבה זורמת של מסגרות תגובה לפי סדר ההשלמה.

תואם את כתיבת `Set-Cookie` ואת כתיבת כותרות התגובה באמצעות מחסום כתיבה, שואב מחדש תוצאות חילוץ אסינכרוניות כמו זהות וקודי אימות בתוך אותו מקבץ באמצעות מטמון הקשר המקובץ, ומבטל אוטומטית משימות שלא הושלמו בעת ניתוק או תום זמן של הלקוח.

הגדרת פרוטוקול התקשורת באופס-ליין מופיעה ב-[hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire), ויחסי שירות ה-HTTP מופיעים ב-[http/srv](https://github.com/anydb-run/api/tree/main/http/srv).

## דוגמאות שימוש

הוסיפו יבוא ל-`moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

ממשו את `RpcHandler` והצמידו אותו כשירות HTTP:

```moonbit
priv struct MyApi {
  ext_user : @core.ExtKey[String]
}

impl @core.RpcHandler for MyApi with fn func_meta(_self, func_id) {
  match func_id {
    1U => { is_stream: false, writes_head: false, name: "echo", }
    2U => { is_stream: false, writes_head: true, name: "signin", }
    3U => { is_stream: true, writes_head: false, name: "ticks", }
    _ => @core.FuncMeta::default()
  }
}

impl @core.RpcHandler for MyApi with fn call(self, ctx, func_id, _call_id, arg, tx) {
  match func_id {
    1U => {
      // קריאות מרובות באותו מקבץ משתפות את אותה תוצאת חילוץ
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // לאחר הצהרה על writes_head ניתן לכתוב בבטחה את כותרות התגובה והקוקיס
      @core.SetCookie(ctx).set_max("sid", "tok")
      @core.SetHeader(ctx).set("X-Role", "member")
      tx.send_ok("ok")
    }
    3U => {
      let stx : @core.StreamTx[UInt32] = @core.StreamTx(tx)
      for i in 0U..<5U {
        if !stx.send(i) {
          break
        }
      }
      tx.send_status(StreamEnd)
    }
    _ => tx.send_status(MissFunc)
  }
}

// הצמידו לנתב והגדירו את פרמטרי הטיפול המקובץ
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## הסברת הממשקים

### תזמון והגדרת שירות

- `RpcHandler`: מאפיין הפצת נקודת קצה בצד השרת, הכולל `func_meta(func_id)` וקריאה אסינכרונית `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`: מטא-נתונים סטטיים לתזמון פונקציה, הכוללים את השדות `is_stream`, `writes_head` ו-`name`; ניתן לבנות ערך ברירת מחדל באמצעות `FuncMeta::default()`
- `RpcConfig`: הגדרות מגבלות מקבץ ותום זמן, הכוללות `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms` ו-`head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`: מחשב את הגבול העליון של בתים בגוף הבקשה, כולל עומס המטא-נתונים
- `RpcService(handler, cfg?)`: אורז את `RpcHandler` כ-`@srv.Service`, מקבל בקשות מקובצות מסוג `PUT` ומחזיר מסגרות בזרימה
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: מספר המילישניות של תום זמן המתנה כברירת מחדל למחסום כתיבת כותרות התגובה

### הקשר מקובץ וחולצים

- `Ctx(req, extra_li?, resp_headers?)`: הקשר ביצועים משותף לבקשת HTTP מקובצת יחידה
- `Ctx::extract(key, loader)`: לפי מפתח מסוג `ExtKey[T]`, מבצע את `loader` פעם אחת בלבד באותו מקבץ ומטמין את התוצאה או השגיאה
- `ExtKey()`: מקצה מפתח ייחודי גלובלי לסוג חולץ מקובץ
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: קורא את כותרות הבקשה התחתונות, את שם המתחם, את כתובת ה-IP של הלקוח לאחר פירוש, את מאפייני הבקשה ואת משתני הסביבה
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: קורא לפי בתים של סוג את עומס ההרחבה המקובץ או את תשובת קוד האימות
- `Ctx::resp_headers()`: שואב את קבוצת כותרות התגובה שתישלח לאחר שחרור מחסום הכתיבה
- `ClientIp` / `extract_client_ip(ctx)`: מחלץ את כתובת ה-IP של הלקוח לאחר `@mw.RealIp` או לפי פירוש כתובת הצד השני, ו-`to_string()` ממיר אותה למחרוזת
- `SetHeader(ctx)`: מספק `set(name, value)` ו-`append(name, value)` לכתיבת כותרות תגובה
- `SetCookie(ctx)`: מספק `set(attr)`, `set_max(name, value, domain?)` ו-`del(name, domain?)` לכתיבת `Set-Cookie`

### מסגרות תגובה ושליחה בזרימה

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: שולח מסגרת מצב מוצלחת ואת ערך ההחזרה המקודד ב-`icode`
- `FrameTx::send_err(err)`: שולח מסגרת שגיאת עסקים ואת ערך השגיאה המקודד ב-`icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: שולח מסגרת מצב פרוטוקול מוגדרת ומשחרר אוטומטית את מחסום הכתיבה
- `FrameTx::release_head()` / `FrameTx::is_closed()`: משחרר ידנית את מחסום הכתיבה או בודק אם הלקוח כבר ניתק
- `StreamTx(tx)`: שולח זורם בצד השרת האורז את `FrameTx`, המספק `send(item)`, `send_raw(payload)` ו-`is_closed()`
- `StatusError`: חריגת מצב המושלכת בידי חולץ או לוגיקת עזר, הכוללת `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)` ו-`message()`
