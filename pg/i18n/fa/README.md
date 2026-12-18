# pg

کلاینت ناهمگام PostgreSQL که به‌صورت کاملاً با MoonBit پیاده‌سازی شده و بر پایهٔ پایپ‌های اشتراکی و لایهٔ انتقال، اهداف Wasm-GC برای Native و `cloudflare:sockets` در Cloudflare Workers را پشتیبانی می‌کند.

پشتیبانی از احراز هویت SCRAM-SHA-256 / MD5 / متن ساده، ارتقای Direct TLS و StartTLS، درخواست‌های هم‌زمان پایپ، تراکنش انحصاری با بازگردان خودکار در `with_tx`، کش عبارات ازپیش‌تدوین‌شده با ظرفیت ثابت مبتنی بر `@lru.Lru`، ادغام ازپیش‌تدوین در صورت ناکامی کش طی یک رفت‌وبرگشت، کانال اعلان‌های ناهمگام `LISTEN` / `NOTIFY`، مجموعه‌اتصال محدود (`Pool`) و انتقال‌خودکار بین چندین همتا و برقراری هم‌زمان اتصال (`PeerClient` و `ReadOnly`).

## نمونهٔ استفاده

در `moon.pkg` وارد کنید:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

از طریق رشتهٔ اتصال به یک PostgreSQL تک‌نود متصل شوید و پرس‌وجوهای هم‌زمان و تراکنش‌ها را اجرا کنید:

```moonbit
// ساخت پیکربندی از طریق URI و مدیریت خودکار بستن با with_client
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // استفادهٔ هم‌زمان از پایپ و برخورد با کش عبارات ازپیش‌تدوین‌شده در یک اتصال
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // تراکنش انحصاری: در صورت پرتاب خطا در تابع یا لغو ناهمگام، با protect_from_cancel فرمان ROLLBACK ارسال می‌شود
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

برای گره‌های چندگانهٔ PostgreSQL، مسیریابی با دسترس‌پذیری بالا و تلاش مجدد در حالت فقط‌خواندن را فعال کنید:

```moonbit
// پشتیبانی از تجزیهٔ رشتهٔ اتصال چندگره‌ای با جداکنندهٔ ویرگول و برقراری هم‌زمان اتصال
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() رابط Executor را دربر می‌گیرد و در صورت قطع انتقال، انتقال‌خودکار و تلاش مجدد ایمن انجام می‌دهد
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // پرس‌وجوهای نوشتاری پس از قطع اتصال، بی‌سروصدا تکرار نمی‌شوند
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## طراحی بهینه‌سازی عملکرد

- ادغام میکرو-بچ دوطرفه در `Pipeline` اشتراکی [conn](https://github.com/anydb-run/api/tree/main/conn) (`auto_pipeline` به‌طور پیش‌فرض فعال است و با `auto_pipeline` و `auto_pipeline_limit` قابل تنظیم یا غیرفعال‌سازی است): درخواست‌های هم‌زمان روی یک اتصال پس از زمان‌بندی در میکرو-بچ‌های نوشتاری ادغام و ارسال می‌شوند و پاسخ‌ها در روتین‌های خواندن Leader-Follower مطابق ترتیب خط
- لغو پرس‌وجوی خارج از نوار فرستارده و قابلیت مشاهده: `Client` در مرحلهٔ دست‌دادن، `BackendKeyData` را ثبت می‌کند و می‌تواند با ارسال `CancelRequest` از طریق `cancel_query()` پرس‌وجوی کند سمت سرور را لغو کند؛ از لغو زمان‌بندی‌شدهٔ `cancel_on_timeout` و هُک `on_query` برای ثبت زمان اجرای SQL پشتیبانی می‌کند
- واردات و صادرات جریانی با `COPY`: از طریق کانال اختصاصی به‌صورت همگام، نوشتن دسته‌ای با `copy_in` و خروجی بازگشتی فریم‌به‌فریم با `copy_out` را پشتیبانی می‌کند و همراه با مجموعهٔ اتصال محدود `Pool` تراکنش‌های هم‌زمان را جداسازی می‌کند
- کش جملات پیش‌ترکیب‌شده، رمزگشایی ستون‌های نتیجهٔ باینری و حذف تکرار تک‌رویداده با `@lru.Lru`: جملات SQL هم‌شکل بر اساس OID پارامترها در بخش‌های کش برای دستگیره‌های پیش‌ترکیب‌شده ذخیره می‌شوند؛ هنگام ثبت اولیه در کش، `result_formats` بر اساس `@pg_proto.supports_binary_result` از پیش محاسبه می‌گردد؛ در اجرا هنگام برخورد با کش، برای ستون‌هایی که قابلیت رمزگشایی باینری بومی دارند فرمت باینری درخواست می‌شود و برای `type_map` سفارشی یا ستون‌های تاریخ‌زمان، فرمت متنی حفظ می‌ماند؛ هنگام راه‌اندازی سرد هم‌زمان برای SQL یکسان، درخواست‌های پیش‌ترکیب با `@rt.Waiter` ادغام می‌شوند؛ هنگام حذف از کش، پیام `Close(S)` در یک رفت‌وبرگشت واحد برای جملهٔ جدید ادغام می‌گردد
- محافظت وضعیت تراکنش: ارسال `BEGIN`، `COMMIT` یا `ROLLBACK` خام خارج از `with_tx` را مسدود می‌کند؛ در صورت بروز استثنا داخل `with_tx` یا لغو خارجی توسط `@rt.race`، در ناحیهٔ غیرقابل‌لغو `ROLLBACK` ارسال می‌کند

## توضیحات رابط

### پیکربندی و کلاینت تک‌نقطه‌ای

- `Config::from_url(url)`: تجزیهٔ رشتهٔ اتصال `postgres://` / `postgresql://`، پشتیبانی از `sslmode` (مقادیر `prefer` / `allow` مقدار `tls_optional` را تنظیم می‌کنند و در صورت رد TLS توسط سرور به متنی ساده بازمی‌گردند؛ `require` / `verify-*` الزام‌کنندهٔ TLS است)، `sslrootcert`، `sslnegotiation=direct`، `application_name`، `connect_timeout` و `auto_pipeline`؛ `Config` علاوه بر آن از `cancel_on_timeout`، `on_query`، `query_timeout_ms`، `stmt_cache_capacity` و پیکربندی `dialer` نیز پشتیبانی می‌کند
- `Client`: `connect(conf)`، `connect_with(tr, conf)`، `with_client(conf, f)`، `query`، `query_one`، `query_scalar`، `exec`، `simple_query`، `with_tx`، `ping()`، `copy_in`، `copy_out`، `backend_key`، `cancel_query`، `auto_pipeline_enabled`، `flush_count`، `is_idle()`، `is_closed()`، `in_transaction()`، `transaction_status()`، `server_parameter(name)`، `next_notification()`، `try_next_notification()`، `take_notices()`، `set_type_decoder`، `close()`، `close_graceful()`
- `Notification`: ساختار دادهٔ اعلان هم‌زمان، شامل `pid`، `channel` و `payload` است
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: مجموعهٔ اتصال هم‌زمان و محدود مبتنی بر سمافور، از `with_conn`، `with_tx`، `idle_count()`، `total_count()`، `is_closed()` و `close()` پشتیبانی می‌کند و `Executor` را پیاده‌سازی می‌کند
- `Executor`، `Tx`، `QueryResult` و `Row`؛ پیاده‌ساز `Executor` تنها نیاز دارد `query` و `simple_query` را فراهم کند و `query_one` و `exec` پیاده‌سازی پیش‌فرض بر پایه `query` ارائه می‌دهند

### کلاینت همتای پایداری بالا و انواع خطا

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`؛ از طریق `node : Config` قالب پیکربندی تک‌گره‌ای بازنشانی می‌شود و با مجموعه گره‌های همتا و پارامترهای عقب‌نشینی و تقابل در هم آمیزیده و توسط [peer](https://github.com/anydb-run/api/tree/main/peer) زمان‌بندی می‌شود
- `PeerClient`؛ `connect(conf)`، `with_peer(conf, f)`، `read_only()`، `exec`، `query`، `query_one`، `query_scalar`، `simple_query`، `with_tx`، `ping()`، `active_peer()`، `is_closed()`، `reconnect()`، `close()`
- `ReadOnly`؛ برای مسیریابی فقط‌خواندن، `Executor` را پیاده‌سازی و `query_scalar` را فراهم می‌کند تا منطق ذخیره‌سازی بتواند میان گره‌های همتای ثانویه یا همان نمونه اصلی جابه‌جا شود
- `PgError`؛ `Transport(String)`، `Protocol(String)`، `Auth(String)`، `Server(@pg_proto.ServerError)`، `Decode(String)`، `Timeout`، `Closed`؛ متدهای `is_transport()` و `message()` را نیز ارائه می‌دهد

برای رمزگذاری و رمزگشایی پروتکل سطح پایین، به [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto) مراجعه کنید.

## آزمایش محلی در کانتینر

پوشه حاوی محیط آزمایشی PostgreSQL SCRAM-SHA-256 با دو گره است؛ به [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml) مراجعه کنید. با تنظیم `ANYDB_LIVE_DOCKER=1` و اجرای `moon test --target native pg`، آزمایش یکپارچه‌سازی سرانجام‌به‌سرانجام پایگاه داده واقعی اجرا می‌شود.
