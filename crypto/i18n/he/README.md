# crypto

ספריית פרימיטיבים קריפטוגרפיים והרחבה לבייטים אקראיים המיושמת כולה ב-MoonBit, התומכת במטרות Native ו-Wasm-GC כאחד, ללא תלות בקשרי קריפטוגרפיה מובנים בזמן הריצה.

מכסה SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 והשוואה בזמן קבוע, ומענה על צורכי האימות SCRAM-SHA-256 / MD5 של PostgreSQL וכן על צורכי קידוד תקצירים; בייטים אקראיים בקצה Native נקראים דרך ממשקי הקריפטוגרפיה של הפלטפורמה ממקורות אנטרופיה של המערכת, ואילו בסביבות מארחות מסוג Wasm-GC כמו Cloudflare Workers ניתן להזין מקור אקראי של המארח באמצעות הוקים.

## דוגמאות שימוש

הוסיפו ל-`moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

חישוב תקציר מסר, הפקת מפתח והשוואה בזמן קבוע:

```moonbit
// חישוב תקצירי SHA-256 ו-HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// ביצוע הפקת מפתח PBKDF2 בהתאם לכללי SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// שימוש בהשוואה בזמן קבוע כדי למנוע ערוצי צד טימוריים
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

בסביבות שאין בהן התקן אקראי של מערכת ההפעלה (כגון Cloudflare Workers), רישום מקור אקראי של המארח בעת ההפעלה:

```moonbit
// הזנת יוצר בייטים אקראיים ברמה קריפטוגרפית המסופק על ידי המארח
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## הסבר על הממשקים

### אלגוריתמים לתקצירים ולאימות

- `sha256(data)` / `sha256_hex(data)`: חישוב SHA-256 של בייטים גולמיים או של מחרוזת Hex
- `sha1(data)` / `sha1_hex(data)`: חישוב SHA-1 של בייטים גולמיים או של מחרוזת Hex (למשל, לאימות תקצירי סקריפטים ולחישובי ידור)
- `hmac_sha256(key, msg)`: חישוב קוד אימות מסר HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: חישוב מפתח מופק באמצעות PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: חישוב תקציר MD5 לשימוש באימות MD5 המסורתי של PostgreSQL
- `constant_time_eq(a, b)`: השוואה בזמן קבוע של פורשי בייטים באורך קבוע

### קידוד ובייטים אקראיים מאובטחים

- `hex_encode(data)` / `hex_decode(str)`: קידוד בתבנית Hex בת-ספרות קטנות ופיענוח מחרוזת Hex ב-ASCII שאורכה זוגי באופן מחמיר; בפורמט לא תקין מושג `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`: קידוד ופיענוח Base64 תקני; בפורמט לא תקין מושג `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`: קידוד ופיענוח Base64 בטוח ל-URL ללא מילוי (RFC 4648); בדיקת הביטים האחרונים והזרקת `CryptoError` בקלט לא תקין
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: קבלת בייטים אקראיים מאובטחים, רישום הוק למקור אקראי מותאם אישית ובדיקה האם הסביבה הנוכחית כוללת CSPRNG זמין

הקוד המקור והבדיקות האוטומטיות מופיעים ב-[crypto](https://github.com/anydb-run/api/tree/main/crypto).
