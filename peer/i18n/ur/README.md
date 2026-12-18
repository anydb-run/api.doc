# peer

متعدد ہم منصب سروں کے لیے ایک عمومی اعلیٰ دستیابی والی کنکشن مینجمنٹ لائبریری، جو لوڈ بینسنگ حکمتِ عملی کا انتخاب، اُسّی واپسی پر مبنی کول ڈاؤن اور سرکٹ بریکر، سنگل فلائٹ ریکنیکشن اور میجنگ، متبادل ہیجنگ کے ذریعے کنکشن قائم کرنے، نیز پاورٹی محفوظ فیل اوور کی سہولت فراہم کرتی ہے۔

یہ متعدد ہم منصب PostgreSQL، Valkey یا کسی بھی بے حالت سروس سائیڈ نوڈز والے منظرناموں کے لیے موزوں ہے، اور کنکشن مینجمنٹ کو پڑھنے اور لکھنے کی حفاظتی حکمتِ عملیوں سے الگ کرتی ہے: صرف اس صورت میں ریکنیکشن اور دوبارہ کوشش کی جاتی ہے جب کال کرنے والا صراحتاً عمل کو پاورٹی والہ (`retry=true`) قرار دے اور ناکامی کی وجہ ٹرانسپورٹ تہہ کا منقطع ہونا ہو، تاکہ لکھنے کے احکامات خاموشی سے دوبارہ جاری نہ ہوں۔

## استعمال کی مثال

`moon.pkg` میں درآمد کریں:

```moonbit
import {
  "anydb/api/peer",
}
```

متعدد ہم منصب سروں کی فہرست، ہموار وزن دار راونڈ رابن حکمتِ عملی اور متبادل ہیجنگ کی تاخیر ترتیب دیں:

```moonbit
// ہم منصب سروس کے اسٹرنگز کو پارس کریں (اگر پورٹ صراحت سے ظاہر نہ ہو تو default_port استعمال ہوگا)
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

// صرف ریڈ اِن یا پاورٹی والہ عملوں کے لیے retry=true فعال کریں، تاکہ کنکشن منقطع ہونے کے بعد اگلے ہم منصب پر دوبارہ کوشش کی جا سکے
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## الگورتھم اور کارکردگی

- لوڈ بینسنگ: `Order` مساوی وزن اور بغیر کول ڈاؤن والے نوڈز کی صورت میں تیز راستے کے لیے سارٹنگ کو چھوڑتا ہے؛ `RoundRobin` ہموار وزن دار راونڈ رابن اور ایک نوڈ کے لیے مستقل تیز راستہ لاگو کرتا ہے، اور ترجیحی درجہ بندی کے مطابق زیادہ وزن والے ٹریفک کو یکساں طور پر تقسیم کرتا ہے؛ `Random` غیر صفر وزن کے مجموعی نمونے پر مبنی نمونہ گیری کرتا ہے
- اُسّی واپسی پر مبنی کول ڈاؤن: مسلسل ناکام ہم منصب سروں کے لیے کول ڈاؤن کا وقت دگنا ہوتا ہے، جس کی حد `max_cooldown_ms` سے طے ہوتی ہے؛ کامیاب ریکنیکشن کے بعد کول ڈاؤن کا شمار دوبارہ صفر ہو جاتا ہے
- متبادل ہیجنگ کے ذریعے کنکشن قائم کرنا: جب `hedge_ms` مثبت ہو، تو مرکزی ڈائلنگ ہیجنگ حد سے تجاوز کرنے کے باوجود کنکشن قائم نہ کر سکے تو محفوظ نوڈز کو پیشگی فعال کرکے کنکشن کے لیے مقابلہ کرایا جاتا ہے؛ پہلے کامیاب ہونے والا نوڈ کنکشن سنبھال لیتا ہے اور سست شاخ منسوخ کر دیتا ہے
- متوازی سنگل فلائٹ ریکنیکشن: [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) کو دوبارہ استعمال کرتے ہوئے، اگر متعدد کوٹینز ایک ہی وقت میں کنکشن منقطع ہونے پر ریکنیکشن شروع کریں تو انہیں خودکار طور پر ایک ہی کنکشن قائم کرنے کے عمل میں ضم کر دیا جاتا ہے

## انٹرفیس کی وضاحت

### نوڈز کی پارسنگ اور انتخاب کی حکمتِ عملی

- `Peer(host, port, weight?, priority?)`، `Peer::parse(raw, default_port~, weight?, priority?)`، `Peer::parse_many(raws, default_port~, weight?, priority?)`: ہم منصب نوڈز کی تعریف اور انہیں بڑے پیمانے پر پارس کرتے ہیں، IPv4، ڈومین نام اور `[IPv6]:port` فارمیٹس کی حمایت کرتے ہیں
- `Balance`: `Order`، `Random`، `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`، `at(idx)` / `get(idx)`، `length()`، `mark_fail(idx)`، `mark_ok(idx)`

### ہیجنگ کے ذریعے کنکشن قائم کرنا اور کنکشن مینیجر

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: ہم منصب سروں کا مجموعہ اور کول ڈاؤن و ہیجنگ کی ترتیبات
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: `PeerSet` کے مطابق ترتیب میں یا
- `PeerManager[C]`：`connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`، `acquire()`، `run_with_retry(retry~, is_transport_err, f)`، `reconnect()`، `active_peer()`، `is_closed()`، `close()`
- `PeerError`：`InvalidPeerConfig(String)`، `NoAvailablePeer(String)`، `PeerClosed`، اور `message()` می تھڈ فراہم کرتا ہے

## مقامی کنٹینر ٹیسٹنگ

ڈائریکٹری میں موجود کنٹینر کنفیگریشنز کے ذریعے نوڈز کے آف لائن ہونے اور حقیقی وقت میں سوئچ اوور کی نقل تیار کی جا سکتی ہے، دیکھیے [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml)۔
