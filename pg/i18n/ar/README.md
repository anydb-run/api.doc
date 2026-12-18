# pg

عميل PostgreSQL غير متزامن مطبّق بالكامل بلغة MoonBit، يعتمد على أنابيب مشتركة وطبقة نقل تدعم أهداف Native و`cloudflare:sockets` الخاصة بـ Cloudflare Workers ضمن Wasm-GC.

يدعم مصادقة SCRAM-SHA-256 / MD5 / النص الصريح، وترقية TLS المباشر وStartTLS، وطلبات الأنابيب المتزامنة، ومعاملات `with_tx` الحصرية ذات التراجع التلقائي، وتخزين عبارات مُعدّة مسبقًا ذاكرةً مؤقّتة بسعة ثابتة تعتمد على `@lru.Lru`، ودمج إعداد العبارات عند فشل الجلب ضمن رحلة ذهابٍ وعودة واحدة، وقنوات إشعارات `LISTEN` / `NOTIFY` غير المتزامنة، ومجمَع اتصالات محدود الحجم (`Pool`)، والتحوّل إلى نظير بديل والتعويض عند فشل إنشاء الاتصال بين نظراء متعددين (`PeerClient` و`ReadOnly`).

## أمثلة على الاستخدام

أضف الاعتمادية في `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

اتصل بمثيل PostgreSQL منفرد عبر سلسلة اتصال ونفّذ استعلامات ومعاملات متزامنة:

```moonbit
// إنشاء الإعدادات من URI وإدارة إغلاق العميل تلقائيًا باستخدام with_client
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // إعادة استخدام الأنابيب المتزامنة وإصابة تخزين العبارات المُعدّة مسبقًا ضمن الاتصال نفسه
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // المعاملات الحصرية: عند رمي دالة لخطأ أو مواجهة إلغاء غير متزامن، يُرسَل ROLLBACK عبر protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

فعّل التوجيه عالي التوافر وإعادة المحاولة للقراءة فقط عند التعامل مع عقد PostgreSQL متعددة النظراء:

```moonbit
// دعم تحليل سلاسل اتصال متعددة مفصولة بفاصلة والتعويض عند إنشاء الاتصال
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // تُغلّف read_only() واجهة Executor، وتُبديّل إلى نظير بديل وتعيد المحاولة بأمان عند انقطاع النقل
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // لا تُعاد استعلامات الكتابة بصمت بعد انقطاع الاتصال
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## تصميم تحسين الأداء

- دمج الدفعات المصغّرة ثنائية الاتجاه عبر [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` المشتركة (تكون `auto_pipeline` مفعّلة افتراضيًا، ويمكن ضبطها أو تعطيلها عبر `auto_pipeline` و`auto_pipeline_limit`): تُجمَع الطلبات المتزامنة على الاتصال نفسه وتُرسَل ضمن دفعات مصغّرة بعد جدولتها، ثم تُرتَّب الاستجابات حسب تسلسلها في خيوط قراءة Leader-Follower.
- إلغاء الاستعلامات خارج مسار التنفيذ وإمكانية المراقبة: يسجّل `Client` قيمة `BackendKeyData` أثناء مرحلة المصافحة، ويمكن إرسال `CancelRequest` عبر `cancel_query()` لإنهاء الاستعلامات البطيئة على الخادم. كما يدعم الإلغاء الموقّت عبر `cancel_on_timeout` وتسجيل مدة تنفيذ SQL باستخدام خطّاف `on_query`.
- استيراد وتصدير البيانات بالتدفّق عبر `COPY`: يدعم الكتابة المجمّعة باستخدام `copy_in` والإخراج عبر استدعاءات تتابعية لكل إطار باستخدام `copy_out` من خلال قناة حصرية، مع عزل المعاملات المتزامنة بواسطة مجمَع الاتصالات المحدود `Pool`.
- `@lru.Lru` تخزين مؤقت للّجُمَل المُعَدّة مسبقًا، وفكّ ترميز أعمدة النتائج الثنائية، وإزالة تكرار الطلب الواحد: تُقسَّم جمل SQL المتطابقة في الشكل حسب معرف نوع المعامل (OID) لتخزين مقابض الإعداد المسبق؛ وعند إدخال جدول جديد إلى الذاكرة المؤقتة لأول مرة، تُحسَب `result_formats` مسبقًا بناءً على `@pg_proto.supports_binary_result`، وعند إصابتها أثناء التنفيذ تطلب التنسيق الثنائي للأعمدة القادرة على فكّ الترميز الثنائي الأصلي بينما تحتفظ بالتنسيق النصي لأعمدة `type_map` المخصصة أو أعمدة التاريخ والوقت؛ وعند بدء بارد متزامن لنفس جملة SQL تُدمَج طلبات الإعداد المسبق عبر `@rt.Waiter`؛ وعند إزاحة عناصر من الذاكرة المؤقتة تُدمَج رسالة `Close(S)` في رحلة ذهاب وإياب واحدة للجملة الجديدة
- حماية حالة المعاملة: تمنع إرسال `BEGIN` أو `COMMIT` أو `ROLLBACK` غير مشروطة خارج نطاق `with_tx`؛ عند وقوع استثناء داخل `with_tx` أو إلغاء خارجي عبر `@rt.race`، يُرسل `ROLLBACK` ضمن منطقة غير قابلة للإلغاء

## وصف الواجهة

### الإعدادات والعميل أحادي العقدة

- `Config::from_url(url)`: تحليل سلاسل الاتصال `postgres://` / `postgresql://`، يدعم `sslmode` (يعيّن `tls_optional` مع `prefer` / `allow` ويعود إلى نص صريح إذا رفض الخادم TLS؛ بينما `require` / `verify-*` تتطلب TLS)، و`sslrootcert` و`sslnegotiation=direct` و`application_name` و`connect_timeout` و`auto_pipeline`؛ ويضيف `Config` دعمًا لـ`cancel_on_timeout` و`on_query` و`query_timeout_ms` و`stmt_cache_capacity` و`dialer`
- `Client`: `connect(conf)`، `connect_with(tr, conf)`، `with_client(conf, f)`، `query`، `query_one`، `query_scalar`، `exec`، `simple_query`، `with_tx`، `ping()`، `copy_in`، `copy_out`، `backend_key`، `cancel_query`، `auto_pipeline_enabled`، `flush_count`، `is_idle()`، `is_closed()`، `in_transaction()`، `transaction_status()`، `server_parameter(name)`، `next_notification()`، `try_next_notification()`، `take_notices()`، `set_type_decoder`، `close()`، `close_graceful()`
- `Notification`: بنية إشعار غير متزامنة، تتضمن `pid` و`channel` و`payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: مجمّع اتصالات غير متزامن محدود الحجم يعتمد على السيمافور، يدعم `with_conn` و`with_tx` و`idle_count()` و`total_count()` و`is_closed()` و`close()` ويطبّع `Executor`
- `Executor` و`Tx` و`QueryResult` و`Row`: لا يحتاج مطورو `Executor` سوى إلى توفير `query` و`simple_query`، بينما توفر `query_one` و`exec` تطبيقات افتراضية مبنية على `query`

### عملاء الند للند عالية التوافر وأنواع الأخطاء

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: تتيح إعادة استخدام قالب تكوين العقدة الواحدة عبر `node : Config`، مع دمج مجموعة العقد النظيرة ومعلمات التراجع والتحوط بواسطة [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)` و`with_peer(conf, f)` و`read_only()` و`exec` و`query` و`query_one` و`query_scalar` و`simple_query` و`with_tx` و`ping()` و`active_peer()` و`is_closed()` و`reconnect()` و`close()`
- `ReadOnly`: تنفذ `Executor` لتوجيهات القراءة فقط وتوفر `query_scalar`، لتمكين منطق المستودع من التبديل إلى عقدة تابعة نظيرة أو إلى نفس المثيل الرئيسي
- `PgError`: `Transport(String)` و`Protocol(String)` و`Auth(String)` و`Server(@pg_proto.ServerError)` و`Decode(String)` و`Timeout` و`Closed`، مع توفير طريقتي `is_transport()` و`message()`

انظر [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto) لتفاصيل ترميز وفك ترميز البروتوكول الأساسي.

## اختبار الحاويات المحلية

يتضمن الدليل بيئة اختبار PostgreSQL بنظام SCRAM-SHA-256 مكونة من عقدتين، انظر [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). اضبط `ANYDB_LIVE_DOCKER=1` ثم شغّل `moon test --target native pg` لتنفيذ اختبار تكامل شامل لقاعدة بيانات حقيقية من طرف إلى طرف.
