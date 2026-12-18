# blake3

مكتبة تجزئة تشفيرية BLAKE3 مع تحقق من أشجار ميركل الفرعية بالتجزئة، بواجهة وسلوك متوافقان مع مواصفة Rust [b3_tree](https://github.com/u220/b3_tree).

تدعم التجزئة لمرة واحدة، والتلخيص التدفقي التزايدي، ومخرجات XOF الممتدة بأي طول، والتحقق من الرسائل باستخدام مفتاح، واشتقاق المفاتيح من سياق، واستدعاءات تجزئة كل كتلة فرعية، والدمج التدفقي للكتل (`Merger`). وتفعّل في أهداف Native ملحقات C بتوزيع وقت التشغيل ARMv8 NEON وx86_64 AVX-512F+BW / AVX2، وتفعّل في أهداف Wasm الضغط المتوازي SIMD128، وتعمل في أهداف Wasm-GC وJS بتنفيذ مسجّلات قياسي خالٍ من التخصيص.

## أمثلة على الاستخدام

أضِفها إلى `moon.pkg`:

```moonbit
import {
  "anydb/api/blake3",
}
```

لحساب التلخيص القياسي، والتجزئة بالمفتاح، والدمج التزايدي حسب الكتل:

```moonbit
// تجزئة قياسية لمرة واحدة وتجزئة الشرائح
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// التحقق بالمفتاح واشتقاق المفاتيح من السياق
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// إخراج تجزئة كل كتلة فرعية لمرة واحدة، لاستئناف النقل عند نقطة انقطاع والتحقق من الكتل
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// حساب تجزئة كتلة فرعية لكتلة بيانات واحدة عند الإزاحة المحددة بشكل مستقل، ثم دمجها بترتيب لاستعادة تجزئة الجذر
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

التجزئة التدفقية التزايديّة، واستدعاءات تجزئة كل كتلة فرعية، ودمج الجذر تدفقيًا:

```moonbit
// الكتابة التدفقية القياسية ومخرجات التوسيع (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// الكتابة تدفقيًا وتفعيل استدعاءات تجزئة الكتل الفرعية عند حدود الكتل
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// استخدام مدمِّج تدفقي لإدخال التجزئات الفرعية بالترتيب لاستعادة تجزئة الجذر
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## شرح الواجهات

### أنماط التجزئة الأساسية والمفاتيح

- `empty_hash()`: تُرجع تجزئة BLAKE3 القياسية للمدخلات الفارغة
- `hash(data)`: تحسب التجزئة القياسية لـ `BytesView`
- `hash_xof(data, out_len)`: تولّد تجزئة بمخرجات قابلة للتوسيع بالطول المحدد بالبايتات
- `keyed_hash(key, data)`: تحسب BLAKE3-MAC باستخدام مفتاح
- `derive_key(context, key_material)`: تشتق مفتاحًا بناءً على سلسلة سياق معزولة النطاق
- `hash_uint64_block(m0, ..., m15, block_len)`: تنفّذ ضغطًا خاليًا من التخصيص لكتلة واحدة محملة في مسجّلات الرسالة، وتُرجع أول 64 بتًا بترتيب little-endian

### أشجار الكتل الفرعية والدمج المتوازي

- `hash_with(data, on_block, block_size?)`: تجتاز البيانات بحجم كتلة من قوى العدد 2، وتُخرج لكل كتلة `(offset, block_len, sub_hash)`، ثم تُرجع تجزئة الجذر
- `hash_blocks(data, block_size?)`: تُرجع زوجًا `(root_hash, block_hashes)`
- `part_hash(offset, is_only, data, block_size?)`: تحسب بشكل مستقل تجزئة كتلة فرعية لبيانات محاذية عند `offset` (اضبط `is_only = true` إذا كان الطول الإجمالي لا يتجاوز حجم الكتلة الواحدة)
- `merge_root(hashes)`: تدمج تجزئات الكتل الفرعية المرتبة دفعة واحدة لاستعادة تجزئة الجذر
- `Merger`: `Merger()`، `push(sub_hash)`، `finalize()`، `reset()`، `count()`، `is_empty()`، لدمج التجزئات الفرعية تدفقيًا وبشكل تزايدي

### الحساب التزايدي التدفقي والثوابت

- `Hasher(block_size?)`، `Hasher::keyed(key, block_size?)`، `Hasher::derive_key(context, block_size?)`، `Hasher::with_callback(on_block, block_size?)`: لبناء أنواع مختلفة من أدوات التجزئة التدفقية
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: لإلحاق بيانات `BytesView` تزايديًا، أو استخراج التلخيص، أو إعادة ضبط الحالة
- `OUT_LEN`، `KEY_LEN`، `CHUNK_LEN`، `MIN_SIZE`: ثوابت الأطوال القياسية
- `Blake3Error`: `InvalidBlockSize`، `InvalidOffset`، `InvalidLength`، مع توفير طريقة `message()`

## تقييم الأداء

${ ./bench.md }

راجع [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) للاطلاع على شيفرة التقييم وسكربتات الرسم.
