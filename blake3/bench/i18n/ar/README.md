# blake3/bench

مجموعة اختبارات أداء التجزئة التشفيرية BLAKE3 ودمج الأشجار الفرعية المقسّمة، تقيس الإنتاجية عبر الأهداف وتُقارن بمكتبتَي Rust الرسميتين `blake3` و`b3_tree`.

المكتبة الأساسية في [blake3](https://github.com/anydb-run/api/tree/main/blake3)، وأدوات الاختبارات العامة في [bench](https://github.com/anydb-run/api/tree/main/bench).

## طريقة التشغيل

تشغيل اختبارات release تحت Native أو Wasm-GC (يُخرِج مؤشرات بصيغة JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

تشغيل مجموعة Rust المرجعية والتقييم الشامل عبر الأهداف باستخدام MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

المعاينة محليًا أو إنشاء رسوم SVG مقارنة، وتشغيل أخذ عينات النقاط الساخنة وتحليل WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## بنود التقييم

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: إنتاجية التجزئة الفرديّة لـ `@blake3.hash` عند أحجام إدخال مختلفة
- `hash_blocks_4m`: الوقت الذي يستغرقه `@blake3.hash_blocks` لإخراج جميع تجزئات الكتل الفرعيّة من حمولة كبيرة
- `merge_root`: الوقت الذي يستغرقه `@blake3.merge_root` لتنفيذ دمج شجرة ميركل على مصفوفة تجزئات الكتل الفرعيّة
