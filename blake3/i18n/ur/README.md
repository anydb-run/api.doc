# blake3

BLAKE3 کریپٹوگرافک ہیش اور بلاک مرکل سب ٹری تصدیقی لائبریری، جس کے انٹرفیس اور طرزِ عمل Rust کی [b3_tree](https://github.com/u220/b3_tree) طرزِ کار سے مطابقت رکھتے ہیں۔

یہ یک بارہ ہیشنگ، اسٹریم انکریمنٹل ڈائجسٹ، XOF بے حد طویل آؤٹ پٹ توسیع، کلید پیغام تصدیق، کنٹیکسٹ کلید اخذ، ہر بلاک کے سب ہیش کے لیے کال بیک اور اسٹریم بلاک انضمام (`Merger`) کی حمایت کرتی ہے؛ Native ٹارگٹ پر ARMv8 NEON اور x86_64 AVX-512F+BW / AVX2 کو رن ٹائم ڈسپاچ والی C ایکسٹینشنز کے ذریعے فعال کرتی ہے، Wasm ٹارگٹ پر SIMD128 متوازی کمپریشن فعال کرتی ہے، اور Wasm-GC و JS ٹارگٹس پر صفر الاٹمنٹ والی اسکیلر رجسٹر نفاذ چلاتی ہے۔

## استعمال کی مثالیں

`moon.pkg` میں شامل کریں:

```moonbit
import {
  "anydb/api/blake3",
}
```

معیاری ڈائجسٹ، کلید ہیش اور بلاک کے حساب سے انکریمنٹل انضمام کا حساب لگائیں:

```moonbit
// معیاری یک باری ہیشنگ اور سلائس ہیشنگ
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// کیڈ تصدیق اور کنٹیکسٹ کی ڈیرائیویشن
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// ہر بلاک کے سب ہیش کو یک بارہ آؤٹ پٹ کریں، وقفے سے دوبارہ شروع اور بلاک تصدیق کے لیے
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// آف سیٹ پر موجود ایک ڈیٹا بلاک کا سب ہیش الگ سے حساب لگائیں، پھر ترتیب وار انضمام کرکے روٹ ہیش بحال کریں
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

اسٹریم انکریمنٹل ہیش، ہر بلاک کے سب ہیش کال بیک اور اسٹریم روٹ انضمام:

```moonbit
// معیاری اسٹریمنگ رائیٹ اور توسیعی آؤٹ پٹ (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// اسٹریم میں لکھیں اور بلاک کی حد پر سب ہیش کال بیک فعال کریں
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// اسٹریم مرجر استعمال کرکے سب ہیشز کو ترتیب وار داخل کریں اور روٹ ہیش بحال کریں
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## انٹرفیس کی وضاحت

### بنیادی ڈائجسٹ اور کیڈ موڈز

- `empty_hash()`: خالی ان پٹ سے متعلق معیاری BLAKE3 ڈائجسٹ واپس کرتا ہے
- `hash(data)`: `BytesView` کا معیاری ڈائجسٹ حساب لگاتا ہے
- `hash_xof(data, out_len)`: مقررہ بائٹ لمبائی کا توسیعی آؤٹ پٹ ڈائجسٹ تیار کرتا ہے
- `keyed_hash(key, data)`: کلید استعمال کرکے BLAKE3-MAC حساب لگاتا ہے
- `derive_key(context, key_material)`: ڈومین علیحدگی والے کنٹیکسٹ اسٹرنگ کی بنیاد پر کلید اخذ کرتا ہے
- `hash_uint64_block(m0, ..., m15, block_len)`: پیغام رجسٹرز میں رکھے گئے ایک بلاک پر صفر الاٹمنٹ کمپریشن انجام دے کر لٹل اینڈین ترتیب کے پہلے 64 بٹ صحیح اعداد واپس کرتا ہے

### بلاک سب ٹری اور متوازی انضمام

- `hash_with(data, on_block, block_size?)`: 2 کی قوت کے حساب سے بلاک سائز کے ذریعے ہر بلاک `(offset, block_len, sub_hash)` کو ٹریس کرکے آؤٹ پٹ دیتا ہے اور روٹ ہیش واپس کرتا ہے
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` ٹیپل واپس کرتا ہے
- `part_hash(offset, is_only, data, block_size?)`: `offset` پر متراجم ایک بلاک ڈیٹا کا سب ہیش الگ سے حساب لگاتا ہے (جب کل لمبائی ایک بلاک سے زیادہ نہ ہو تو `is_only = true` مقرر کریں)
- `merge_root(hashes)`: ترتیب وار ہر بلاک کے سب ہیشز کو یک بارہ انضمام کرکے روٹ ڈائجسٹ بحال کرتا ہے
- `Merger`: `Merger()`، `push(sub_hash)`، `finalize()`، `reset()`، `count()`، `is_empty()`، سب ہیشز کا اسٹریم انکریمنٹل انضمام

### اسٹریمنگ انکریمنٹل حساب اور مستقلات

- `Hasher(block_size?)`، `Hasher::keyed(key, block_size?)`، `Hasher::derive_key(context, block_size?)`، `Hasher::with_callback(on_block, block_size?)`：تمام اقسام کے اسٹریمنگ ہیشرز کی تعمیر
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`：درجہ وار `BytesView` ڈیٹا شامل کرنا، خلاصہ نکالنا یا حالت ری سیٹ کرنا
- `OUT_LEN`، `KEY_LEN`، `CHUNK_LEN`، `MIN_SIZE`：معیاری لمبائی مستقلات
- `Blake3Error`：`InvalidBlockSize`، `InvalidOffset`، `InvalidLength`، `message()` طریقہ فراہم کرتا ہے

## کارکردگی کا جائزہ

${ ./bench.md }

بینچ مارک ماخذی کوڈ اور پلاٹنگ اسکرپٹ کے لیے [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) دیکھیں۔
