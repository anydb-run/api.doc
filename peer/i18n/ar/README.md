# peer

مكتبةٌ عامّة لإدارة اتّصالات عالية التوافر متعدّدة النظراء، توفّر اختيار استراتيجيّات موازنة التحميل، والتهدئة بالتراجع الأسيّ وقطع الدائرة، وإعادة الاتصال والانضمام المنفرد، وإنشاء الاتصالات بالتداخل والتحوّط، والتبديل الآمن عند الأعطال مع ضمان المطابقة.

مناسبة لسيناريوهات تضمّ عدّة عقد نظراء من PostgreSQL أو Valkey أو أيّ خادم عديم الحالة، وتفصل إدارة الاتصالات عن استراتيجيّات أمان القراءة والكتابة: لا تُنفَّذ إعادة الاتصال وإعادة المحاولة إلّا عند تحديد المُستدعي صراحةً أنّ العملية متطابقة (`retry=true`) وكان سبب الفشل انقطاعاً في طبقة النقل، لتجنّب إعادة تشغيل تعليمات الكتابة بصمت.

## مثال على الاستخدام

استيرادها في `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

تهيئة قائمة النظراء المتعددين واستراتيجيّة الدوران الموزون السلس وتأخير التداخل والتحوّط:

```moonbit
// تحليل سلاسل النظراء (يُستخدم default_port عند عدم تحديد المنفذ صراحةً)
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

// يُفعَّل retry=true لعمليات القراءة فقط أو المتطابقة فقط، ممّا يسمح بالتبديل إلى نظير تالٍ وإعادة المحاولة بعد انقطاع الاتصال
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## الخوارزميّات والأداء

- موازنة التحميل: يدعم `Order` مساراً سريعاً يتجاوز الفرز عند تساوي الأوزان وخلوّ العقد من التهدئة؛ ويحقّق `RoundRobin` الدوران الموزون السلس مع مسار ثابت سريع للعقدة الواحدة، موزّعاً حركة المرور عالية الوزن بالتساوي حسب مستويات الأولويّة؛ ويعتمد `Random` على عيّنة تراكميّة لأوزان غير صفرية
- التهدئة بالتراجع الأسيّ: تتجنّب النظراء الذين يفشلون متتاليّاً من خلال زيادة زمن التهدئة بالتضاعف، بحدّ أقصى تحدّده `max_cooldown_ms`، ويُعاد تعيين عدّاد التهدئة بعد نجاح إعادة الاتصال
- إنشاء الاتصالات بالتداخل والتحوّط: عند كون `hedge_ms` موجباً، إذا تجاوز الاتصال الرئيسيّ عتبة التحوّط دون إنشاء اتصال، تُشغَّل عقدة بديلة مسبقاً للتنافس على إنشاء الاتصال، ويتولّى الناجح الأوّل الاتصال ويلغي الفرع الأبطأ
- إعادة الاتصال المنفردة المتزامنة: يعيد استخدام [singleflight](https://github.com/anydb-run/api/tree/main/singleflight)، عند تحفيز خيوط برمجية متعدّدة لإعادة الاتصال بعد انقطاع الاتصال في وقت واحد، تُدمَج تلقائيّاً في اتصال واحد

## وصف الواجهات

### تحليل العقد واستراتيجيّات الاختيار

- `Peer(host, port, weight?, priority?)`، `Peer::parse(raw, default_port~, weight?, priority?)`، `Peer::parse_many(raws, default_port~, weight?, priority?)`: تعريف وتحليل عقد النظراء دفعةً واحدة، وتدعم تنسيقات IPv4 وأسماء النطاقات و`[IPv6]:port`
- `Balance`: `Order`، `Random`، `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`، `at(idx)` / `get(idx)`، `length()`، `mark_fail(idx)`، `mark_ok(idx)`

### إنشاء الاتصالات بالتحوّط ومدير الاتصالات

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: مجموعة النظراء وإعدادات التراجع والتحوّط
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: إطلاق اتصال تسلسليّ أو متوازٍ بالتحوّط حسب سلسلة اختيار `PeerSet`
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`، `acquire()`، `run_with_retry(retry~, is_transport_err, f)`، `reconnect()`، `active_peer()`، `is_closed()`، `close()`
- `PeerError`: `InvalidPeerConfig(String)`، `NoAvailablePeer(String)`، `PeerClosed`، توفّر طريقة `message()`

## اختبار الحاويات المحلّي

يمكن استخدام تكوينات الحاويات في المجلّد لمحاكاة تعطّل العقد والتبديل الفوري، انظر [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
