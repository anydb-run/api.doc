# bench

مكتبة مساعدة مشتركة بين الحزم الفرعية لاختبارات الأداء المصغّرة، توفّر عدّاد وسيط تكيّفي وباني بيانات اختبار حتمي وأدوات تنسيق مؤشرات JSON، وتدعم أهداف Native وWasm وWasm-GC وJS.

## مثال الاستخدام

الاستيراد في `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

استخدام عدّاد الوسيط التكيّفي لقياس مدد التشغيل المتزامن وغير المتزامن للأنوية، مع إخراج مؤشرات موحّدة مهيكلة:

```moonbit
// تجهيز شرائح إدخال حتمية وتنفيذ عدّاد قياس مصغّر تكيّفي
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// إخراج مؤشرات JSON بصيغة معدل انتقال البايتات
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## وصف الواجهات

### عدّاد الوسيط التكيّفي

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: يعاير عدد التكرارات عبر جلسة إحماء واحدة أو ميزانية زمنية ويعيد `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: يقيس الوسيط بالميكروثانية لكل دورة في الأعباء غير المتزامنة

### البيانات الحتمية ومؤشرات JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: توليد تسلسل بايتات شبه عشوائي قابل للتكرار عبر اختبارات الأداء
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: بناء كائن JSON قياسي لنتائج اختبارات الأداء

انظر إلى [bench](https://atomgit.com/anydb/api/tree/main/bench) للكود المصدر والاختبارات.
