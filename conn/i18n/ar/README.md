# conn

محرك اتصال أساسي مشترك بين PostgreSQL وValkey، يوفر أنابيب Leader-Follower مزدوجة الاتجاه مع دمج الدفعات المصغّرة، ومجمّع ذاكرة تخزين مؤقت للاتصال الأولي المنفرد حسب المفتاح، ومجمّع اتصالات محدود بإشارة سيمافور.

يجمع قراءة وكتابة المقابس مزدوجة الاتجاه، ودمج الكتابة غير المتزامنة، والتفريغ الدُّفعي باستخدام `@rt.pause()`، وفكّ ترميز استجابة Leader-Follower وتوزيعها، وتجاوز الإلغاءات المتزامنة، والتحكم الحصري في المعاملات، في حزمة واحدة، مما يتيح لعملاء البروتوكول في الطبقة العليا التركيز على تحليل الإطارات والطبقة الدلالية. يقع مخزن القراءة الانسيابي المنزلق `ReadBuf` في [buf](https://github.com/anydb-run/api/tree/main/buf).

## أمثلة الاستخدام

يُستورد في `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

بناء أنبوب مزدوج الاتجاه عام على أساس طبقة النقل ومحوّلات ترميز البروتوكول، مع إعادة استخدام الاتصالات حسب عنوان العقدة في مجمّع الاتصالات:

```moonbit
// تكييف تدفق إطارات الطلبات والاستجابات عبر Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// تنفيذ متزامن مزدوج الاتجاه، مع دمج تلقائي داخلي للكتابات المتجاورة في دفعات مصغّرة
let reply = pipe.execute(wire_bytes, req)

// تخزين الاتصالات مؤقتًا حسب العنوان، مع دمج تلقائي لأول اتصال متزامن في اتصال منفرد
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## التصميم والأداء

- دمج الكتابة في دفعات مصغّرة: تحت قفل الإقصاء المتبادل للكتابة، يُخزَّن الإطارات المرسلة مؤقتًا ثم يُستخدم `@rt.pause()` للتنازل عن شريحة جدولة المهمة المصغّرة الحالية، وتُجمَّع الرسائل المقدَّمة من الخيوط المتزامنة في الجولة الواحدة في عملية كتابة واحدة. يخضع الحد الأقصى لـ `WRITE_COALESCE_LIMIT`، مما يقلل من استدعاءات النظام والتفاعلات ذهابًا وإيابًا مع وقت التشغيل الحرج
- تقارب القراءة باستخدام Leader-Follower: في أي لحظة، يقرأ خيط قائد واحد فقط من تدفق النقل، ويُسلّم البيانات تباعًا إلى الطلبات في مقدمة الطابور أو يتجاوز الطلبات الملغاة. قبل الإكمال أو الخروج، يُوقظ الخيط التالي المنتظر، مما يمنع التنافس بين القراء وعدم محاذاة الأنابيب
- التحكم الحصري في المعاملات: تحظر `with_exclusive` الطلبات المتزامنة العادية اللاحقة حتى تكتمل المعاملة أو العملية الدفعية، مما يمنع تداخل كتابات الخيوط الأخرى في تدفق المعاملة

## وصف الواجهات

### محوّلات البروتوكول والأنابيب مزدوجة الاتجاه

- `Codec[Req, Resp]` و`StepResult[Resp]`: تفصل بين الإدخال الثنائي المجزأ وتحديد اكتمال الطلب عبر `feed` و`step` و`on_fatal`؛ يحتوي `StepResult` على `NeedMore` و`Done(Resp)` و`Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: ينشئ أنبوب اتصال مزدوج الاتجاه
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: يقدّم شرائح البايتات أو يكتب مباشرة في `@buf.ByteBuf` المشترك وينتظر الاستجابة
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: التحكم الحصري في المعاملات، وسحب الإطارات المرسلة خطوة بخطوة، وانتظار فراغ طابور الكتابة
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: الاستعلام عن حالة الأنبوب ومعالجة الأعطال

### مجمّعات الاتصالات وتصنيف الأخطاء

- `Pool(is_closed~, close_conn~, closed_error~)`: مجمّع اتصالات يعيد الاستخدام حسب المفتاح مع الاتصال الأولي المنفرد، ويوفّر `acquire(key, open)` و`get_if_live(key)` و`invalidate(key)` و`close_all()` و`is_closed()` و`length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: مجمّع اتصالات محدود قائم على السيمافور، يدعم فحص صحة الإرجاع مع `with_conn(f)` و`idle_count()` و`total_count()` و`is_closed()` و`close()`
- `classify_error(err)` و`ErrKind` (`Closed`، `Timeout`، `Transport(String)`، `Other`): تصنيف الأخطاء الأساسية إلى فئات أخطاء موحدة

راجع الكود المصدري والاختبارات في [conn](https://github.com/anydb-run/api/tree/main/conn).
