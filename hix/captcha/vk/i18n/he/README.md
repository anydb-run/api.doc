# hix/captcha/vk

אחסון אחורי חסר מצב לזרעי קודי אימות קליק, המבוסס על Redis / Valkey.

מממש את המאפיין `Store` של [captcha](https://github.com/anydb-run/api/tree/main/captcha), כותב את הזרע ההקסדצימלי של האתגר שהונפק כמפתח עם TTL ב-Valkey או ב-Redis, ובזמן האימות מבצע מחיקה אטומית למניעת שימוש חוזר; מתאים לשירותים רב-מוסדיים ולפריסה חסרת מצב של Cloudflare Workers.

למידלוור קודי האימות ולעטיפת פרוטוקול השורה ראו [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha), וללקוח Valkey ראו [vk](https://github.com/anydb-run/api/tree/main/vk).

## דוגמת שימוש

הוספה ל-`moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

העבר מופע לקוח כלשהו המממש את `@vk_client.Executor` כדי לבנות את האחסון ולחבר אותו לשירות קודי האימות:

```moonbit
// בניית האחסון באמצעות לקוח Valkey או לקוח Peer (קידומת מפתח ברירת מחדל: "cap:")
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## תיאור הממשק

- `VkCaptchaStore(exec, prefix?)`: בונה אחסון קודי אימות המבוסס על `@vk_client.Executor`; קידומת מפתח ברירת מחדל היא `"cap:"`
- `Store::put(seed, ttl_s~)`: מבצע `SET <prefix><hex_seed> 1 EX <ttl_s>` כדי לכתוב זרע הממתין לאימות
- `Store::del(seed)`: מבצע `DEL <prefix><hex_seed>` כדי לצרוך את הזרע ולהחזיר האם הוא קיים; תקלות העברה או פרוטוקול בשכבה התחתונה מומרות באופן אחיד ל-`StoreError`
