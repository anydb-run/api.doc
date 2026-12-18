# peer

ספרייה כללית לניהול חיבורים בעלי זמינות גבוהה למספר רב של קצות שווים, המספקת בחירת אסטרטגיות איזון עומס, התקררות בדעיכה מעריכית וניתוק זרם, מיזוג חיבור מחדש של פעולה יחידה, יצירת חיבורים בהתנגשות מתחלפת והחלפת כשל בטוחה באופן אידמפוטנטי.

מתאימה לתרחיש המכיל מספר צמתים שירותיים ללא מצב של PostgreSQL, Valkey או כל שרת ללא מצב אחר, ומפרידה בין ניהול החיבורים לבין אסטרטגיות בטיחות קריאה-כתיבה: חיבור מחדש וניסיון חוזר יבוצעו רק כאשר הצד הקורא מצאן במפורש כי הפעולה אידמפוטנטית (`retry=true`) והכשל נבע מקרעיית שכבת ההעברה, כדי למנוע השמעה מחדש שקטה של הוראות כתיבה.

## דוגמאות שימוש

השגו ב-`moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

הגדרו רשימת קצות, אסטרטגיית סיבוב משוקלל חלק ושהיית התנגשות מתחלפת:

```moonbit
// ניתוח מחרוזת קצות (אם לא צוין פורט במפורש, ייستخدم default_port)
let p1 = @peer.Peer::parse("10.0.0.1:6379", default_port=6379, weight=2)
let p2 = @peer.Peer::parse("10.0.0.2", default_port=6379, weight=1)

let conf = @peer.PeerConfig(
  [p1, p2],
  balance=@peer.Balance::RoundRobin,
  hedge_ms=50,
)
let mgr = @peer.PeerManager::connect(
  conf,
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  peer => open_backend(peer),
)
defer mgr.close()

// הפעילו retry=true רק לפעולות קריאה בלבד או אידמפוטנטיות, כדי לאפשר מעבר לקצה הבא וניסיון חוזר לאחר ניתוק
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## אלגוריתמים וביצועים

- איזון עומס: `Order` תומך במסלול מהיר המדלג על מיון כאשר כל הקצות בעלי משקל שווה ואין צומת בהתקררות; `RoundRobin` מיישם סיבוב משוקלל חלק ומסלול מהיר קבוע לצומת יחידה, ומפזר באופן אחיד תעבורה בעלת משקל גבוה על פני רמות סדר עדיפויות; `Random` מבוסס על דגימה הצטברית לפי משקלים שאינם אפס
- התקררות בדעיכה מעריכית: קצות שנכשלו ברצף יימנעו באמצעות זמן התקררות המוכפל בהדרגה, במגבלת `max_cooldown_ms`; לאחר הצלחת חיבור מחדש, ספירת ההתקררות תאופס
- יצירת חיבורים בהתנגשות מתחלפת: כאשר `hedge_ms` חיובי, אם החיוג הראשי חצה את סף ההתנגשות אך עדיין לא נוצר חיבור, יושקו מוקדם צומות גיבוי להתחרות ביצירת חיבור; הצומת הצוחקת ראשונה תשתלט על החיבור ותבטל את הענף האיטי
- חיבור מחדש מקבילי של פעולה יחידה: שימוש חוזר ב-[singleflight](https://github.com/anydb-run/api/tree/main/singleflight); כאשר מספר קורינות מגיבות בו-זמנית לניתוק, הן יאוחדו אוטומטית לחיבור יחיד

## תיאור הממשקים

### ניתוח צמתים ואסטרטגיות בחירה

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: הגדרה וניתוח קבוצתי של צמתים שווים, תומך ב-IPv4, שמות מתחם ופורמט `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`：`select()`、`at(idx)` / `get(idx)`、`length()`、`mark_fail(idx)`、`mark_ok(idx)`

### חיבורים גגתיים ומנהל החיבורים

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`：אוסף עמיתים והגדרות backoff וhedging
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`：שליחת חיבורים סדרתיים או מקביליים (hedged) לפי רצף הבחירה ב-`PeerSet`
- `PeerManager[C]`：`connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`、`acquire()`、`run_with_retry(retry~, is_transport_err, f)`、`reconnect()`、`active_peer()`、`is_closed()`、`close()`
- `PeerError`：`InvalidPeerConfig(String)`、`NoAvailablePeer(String)`、`PeerClosed`，מצרף שיטת `message()`

## בדיקות מכל מקומי

ניתן להשתמש בהגדרות המכלים שבתיקיה כדי לדמות כשל צמתים והחלפה בזמן אמת, ראו [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
