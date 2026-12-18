# captcha

مكتبة توليد والتحقق من رموز التحقق بنقاط جسيمات ضوئية، تدعم في الوقت نفسه الأهداف Native وWasm وWasm-GC وJS.

يُعرض صورة التحدي على هيئة رسوم متحركة ديناميكية بصيغة WebP، وتعتمد داخليًا على [webp](https://github.com/anydb-run/api/tree/main/webp) لإتمام الترميز الفاقِد للرسوم المتحركة، كما تضمن من خلال اشتقاق المفاتيح الحتمي باستخدام [blake3](https://github.com/anydb-run/api/tree/main/blake3) وتدفق الأعداد شبه العشوائية WyRand توافق مناطق الإصابة عديمة الحالة مع تطبيق Rust إحداثيًا تلو الآخر.

## أمثلة الاستخدام

أدخلها في `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha",
}
```

توليد رمز التحقق، وعرض تلميحات التفاعل، وحفظ نقرات المستخدم بشكل دائم والتحقق منها بشكل غير متزامن:

```moonbit
// طريقة الدالة النقية الخالية من عمليات الإدخال/الإخراج (مناسبة للحالات التي يتحكم فيها المضيف بنفسه في التخزين غير المتزامن)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// يكتب المضيف البيانات في التخزين بشكل غير متزامن، ثم يحذف البذرة seed ذريًا عند التحقق، وبعدها يتحقق من إحداثيات النقر
@captcha.verify_clicks(cfg, salt, seed, clicks)

// طريقة Store غير المتزامنة (تدعم تعليق الإجراءات المشتركة وربطها بتخزين خلفي)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// توليد التحدي وكتابته بشكل غير متزامن في store (مع وقت انتهاء صلاحية من المستوى الثواني ttl_s~)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips هي رسومات تلميح SVG مرتبة، وch.rounds[0].webp هي تدفق بايتات WebP ديناميكي

// عند التحقق، يتم استهلاك البذرة عبر del(seed) الذري، وتُلغى البذرة بعد التحقق
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

استخدام دوال مستقلة لاستنتاج منطقة الإصابة أو توليد جولة تحدي واحدة:

```moonbit
// استنتاج نقاط التحقق فقط، من دون تنفيذ عرض الصور
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// عرض رسومات التفاعل والـ WebP الديناميكي لجولة محددة بشكل مستقل
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## وصف الواجهات

### عقد التخزين غير المتزامن

- `Store`: سمة تخزين حالة التحدي لمرة واحدة بشكل غير متزامن عبر الإجراءات المشتركة، وتتضمن `async fn put(Self, Bytes, ttl_s~ : Int32)` (لكتابة البذرة ووقت انتهاء الصلاحية بالثواني) و`async fn del(Self, Bytes) -> Bool` (لحذف البذرة ذريًا وإرجاع ما إذا كانت صالحة)
- `MemStore(max_entries?, now_ms?)`: تطبيق مرجعي لـ `Store` معتمد على تعيين الذاكرة، ويدعم حدًا أقصى لعدد العناصر واستدعاءً رجعيًا مخصصًا للساعة

### نقاط الدخول للتوليد والتحقق

- `Config` / `Config::default()`: تهيئ عرض اللوحة وارتفاعها، وجودة الترميز، ووقت انتهاء الصلاحية، وعدد الجولات، وهامش الخطأ في الإصابة
- `create_challenge(cfg, salt, seed)`: دالة نقية خالية من عمليات الإدخال/الإخراج، تولّد `Challenge` يتضمن جميع الجولات
- `verify_clicks(cfg, salt, seed, clicks)`: دالة نقية خالية من عمليات الإدخال/الإخراج، تتحقق من إحداثيات النقر وحالة الإصابة بالمناطق الدائرية من دون تخصيص إضافي
- `Captcha(store, salt, config?)`: تربط قيمة الملح `salt` الخاصة بالنشر، والتهيئة الاختيارية `Config`، والواجهة الخلفية للتخزين، ثم تتحقق من المعلمات
- `Captcha::create_with_seed(seed)`: تولّد `Challenge` بشكل غير متزامن وتكتبه في `store` عبر `put(seed, ttl_s~)`
- `Captcha::verify(seed, clicks)`: تطلق استدعاء استهلاك `del(seed)` الذري وتتحقق من إحداثيات النقر
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: تُرجع جميع `Target` (مراكز الدوائر وأنصاف أقطار الإصابة) وفق خوارزمية تخطيط حتمية، وتحدد ما إذا كانت الإحداثيات تصيب الهدف
- `generate_round(cfg, salt, seed, round_idx)`: تعرض صورة `Round` وتلميحات SVG لجولة واحدة بشكل مستقل

### الثوابت والأخطاء

- `SALT_LEN`، `SEED_LEN`، `DEFAULT_TTL_S`، `DEFAULT_MAX_SEEDS`، `MAX_ROUND`: قيود حجم الملح، وحجم البذرة، وفترة الصلاحية الافتراضية، والحد الأقصى الافتراضي لبذور التخزين المؤقت، وعدد الجولات الأقصى
- `CaptchaError`: تشمل `InvalidConfig` و`InvalidRound` و`InvalidLength` و`VerifyFail` و`Expired` و`WebpEncode` و`StoreError(String)`، وتوفر طريقة `message()`

## تصميم البنية

- الاشتقاق التشفيري الحتمي: استخدام `hash_uint64_block` من [blake3](https://github.com/anydb-run/api/tree/main/blake3) لاشتقاق البذور من دون تخصيص داخل سجلات قياسية، مع استخدام `WyRand` لضمان توافق إحداثيات الإصابة عبر الواجهات الخلفية المختلفة
- خلفية الإضاءة ومعالجة الجسيمات دفعةً واحدة: يعتمد توزيع الجسيمات على مصفوفة هياكل تحسب مسبقًا مركبات جيب التمام وجيب الزاوية الطورية، وتسرّع الواجهة الخلفية Native عبر امتدادات C/SIMD رسم الإضاءة على ARM64 NEON وx86_64 AVX2 مع مزج البقع الضوئية من دون تفرع، بينما تشغل الواجهات الخلفية الأخرى مسارات قياسية أو SWAR وتستبعد النطاقات غير المرئية وفق صناديق التغليف

## تقييم الأداء

${ ./bench.md }

راجع [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) للاطلاع على برنامج القياس المرجعي وإعدادات تحليل الوقت المستغرق.
