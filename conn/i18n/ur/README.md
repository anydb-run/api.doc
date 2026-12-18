# conn

PostgreSQL اور Valkey کے درمیان مشترک بنیادی کنکشن انجن، جس میں فل ڈوپلکس مائیکرو-بچ کوآلسنگ والی Leader-Follower پائپ لائنز، کلید پر مبنی سنگل-فلائٹ کنکشن کیش پولز اور محدود سیگنموفور کنکشن پولز شامل ہیں۔

فل ڈوپلکس سوکٹ رائیٹنگ اور ریڈنگ، اسنکرنس رائیٹ کوآلسنگ، `@rt.pause()` بچ فلیشنگ، Leader-Follower ریسنس ڈیکوڈنگ اور ڈسٹری بیوشن، متوازی کینسلیشن اسکیپنگ اور ایکسکلوسیو ٹرانزیکشن گیٹنگ کو ایک ہی پیکیج میں یکجا کیا گیا ہے، تاکہ اپر لیول پروٹوکول کلائنٹس فریم پارسنگ اور سیمینٹک لیئر پر توجہ مرکوز کر سکیں۔ بنیادی اسموٹنگ اسٹریمریڈ ریڈ بفر `ReadBuf` [buf](https://github.com/anydb-run/api/tree/main/buf) میں موجود ہے۔

## استعمال کی مثال

`moon.pkg` میں درآمد کریں:

```moonbit
import {
  "anydb/api/conn",
}
```

ٹرانسپورٹ لیئر اور پروٹوکول کوڈک ایڈاپٹر کی بنیاد پر ایک عمومی فل ڈوپلکس پائپ لائن بنائیں، اور کنکشن پول میں نوڈ ایڈریس کے مطابق کنکشنز دوبارہ استعمال کریں:

```moonbit
// Codec کے ذریعے درخواست اور ریسنس فریم اسٹریم پروٹوکول کو ایڈاپٹ کریں
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// فل ڈوپلکس متوازی اجرا؛ اندرونی طور پر قریبی درخواستوں کے رائیٹس کو خودکار مائیکرو-بچ میں کوآلس کیا جاتا ہے
let reply = pipe.execute(wire_bytes, req)

// ایڈریس کے مطابق کنکشن کیش کریں؛ متوازی پہلے کنکشن کو خودکار سنگل-فلائٹ میں یکجا کیا جاتا ہے
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## ڈیزائن اور کارکردگی

- مائیکرو-بچ رائیٹ کوآلسنگ: رائیٹس میوٹیکل ایگزکلوشن گیٹ کے تحت پہلے بھیجنے کے لیے فریمز کو کیش کریں اور `@rt.pause()` کے ذریعے موجودہ مائیکرو ٹاسک شیڈولنگ سلائس چھوڑ دیں، اسی راؤنڈ میں متوازی کورٹینز کی جانب سے جمع کرائے گئے میسجز کو ایک ہی رائیٹ میں یکجا کریں؛ حد `WRITE_COALESCE_LIMIT` سے متعین ہے، جس سے سسٹم کالز اور ایج رن ٹائم کے انٹرایکشن رٹریپ کم ہوتے ہیں
- Leader-Follower ریڈ کنورجنس: ایک ہی وقت میں صرف ایک لیڈر کورٹین ٹرانسپورٹ اسٹریم پڑھتی ہے، اور اسے باری باری صف کے سب سے پہلے درخواست کو دیتی ہے یا کینسل شدہ درخواستوں کو اسکیپ کرتی ہے؛ مکمل ہونے یا باہر نکلنے سے پہلے اگلی منتظر کورٹین کو جاگاتی ہے، تاکہ ریڈرز کے درمیان متوازی مقابلہ اور پائپ لائن کی جگہ بگڑنے سے بچا جا سکے
- ٹرانزیکشن ایکسکلوسیو گیٹنگ: `with_exclusive` بعد کی عام متوازی درخواستوں کو اس وقت تک بلاک کرتا ہے جب تک ٹرانزیکشن یا بچ آپریشن مکمل نہ ہو جائے، تاکہ دوسری کورٹینز کے رائیٹس ٹرانزیکشن اسٹریم میں شامل نہ ہوں

## انٹرفیس کی وضاحت

### پروٹوکول ایڈاپٹر اور فل ڈوپلکس پائپ لائن

- `Codec[Req, Resp]` اور `StepResult[Resp]`: `feed`، `step`، اور `on_fatal` کے ذریعے ٹکڑوں میں آنے والے بائنری ان پٹ کو درخواست کی تکمیل کی تشخیص سے الگ کرتے ہیں؛ `StepResult` میں `NeedMore`، `Done(Resp)`، اور `Failed(Error)` شامل ہیں
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: فل ڈوپلکس کنکشن پائپ لائن بناتا ہے
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: بائٹ سلائس جمع کراتا ہے یا براہِ راست مشترکہ `@buf.ByteBuf` میں لکھتا ہے اور ریسنس کا انتظار کرتا ہے
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: ایکسکلوسیو ٹرانزیکشن گیٹنگ، فریمز کو ایک قدم میں پمپ اور پش کرنا، اور رائیٹ کیو کے خالی ہونے کا انتظار
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: پائپ لائن کی حالت جانچ اور خرابی کا کنورجنس

### کنکشن پول اور ایرر کی درجہ بندی

- `Pool(is_closed~, close_conn~, closed_error~)`: کلید پر مبنی سنگل-فلائٹ دوبارہ استعمال والا کنکشن پول، جو `acquire(key, open)`، `get_if_live(key)`، `invalidate(key)`، `close_all()`، `is_closed()`، اور `length()` فراہم کرتا ہے
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: سیگنموفور پر مبنی محدود لینڈ-واپس کنکشن پول، جو واپسی پر صحت کی جانچ اور `with_conn(f)`، `idle_count()`، `total_count()`، `is_closed()`، اور `close()` کی حمایت کرتا ہے
- `classify_error(err)` اور `ErrKind` (`Closed`، `Timeout`، `Transport(String)`، `Other`): بنیادی ایررز کو یکساں ایرر کیٹگریز میں درجہ بند کرتا ہے

ماخذ کوڈ اور ٹیسٹ [conn](https://github.com/anydb-run/api/tree/main/conn) میں موجود ہیں۔
