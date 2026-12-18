# ihash/bench

مجموعة اختبارات قياسية للتجزئة غير التشفيرية عالية السرعة وتوليد تدفقات المفاتيح، تقارن الإنتاجية بين [ihash](https://github.com/anydb-run/api/tree/main/ihash) و`Hasher` في المكتبة القياسية لـ MoonBit والتنفيذ المرجعي بلغة Rust.

## طريقة التشغيل

تشغيل اختبارات الإصدار release في بيئة Native أو Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

تشغيل مجموعة Rust المرجعية والتقييم الشامل لـ MoonBit عبر الأهداف المختلفة:

```bash
bun ./ihash/bench/script/run.js
```

معاينة أو إنشاء مخططات SVG مقارنة، بالإضافة إلى تشغيل تحليل الأداء:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## بنود التقييم

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: مقارنة إنتاجية التجزئة بين `@ihash.hash64` و`Hasher` في المكتبة القياسية عند أطوال إدخال مختلفة بالبايتات
- `stream_1m`: إنتاجية `@ihash.Stream::fill` عند توليد 1 MiB من تدفق المفاتيح شبه العشوائي بشكل متواصل
