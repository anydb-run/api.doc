# ihash

AES کے راونڈ فنکشنز اور کثیر سطحی SIMD ٹری فولڈنگ پر مبنی تیز رفتار ہیشنگ، XOF اور جپنی کلا اسٹریم لائبریری، جس کا طرزِ عمل Rust [ihash](https://github.com/u220/ihash) پروٹوکول سے مطابقت رکھتا ہے اور ہر بیک اینڈ ٹارگٹ پر آؤٹ پٹ بٹس یکساں رہتے ہیں۔

Native ٹارگٹس کے لیے ARMv8 Crypto AES اور x86_64 AVX-512 VAES / AES-NI استعمال ہو رہے ہیں (ریائن ٹائم ڈسپاچنگ، اسکیلر فیل بیک بے ہارڈویئر انسٹرکشنز والے پروسیسرز کے ساتھ مطابقت رکھتا ہے)، Wasm ٹارگٹس پر SIMD128 VPERM AES فعال ہے، جبکہ Wasm-GC اور JS ٹارگٹس پر زیرو ہیپ الاکیشن T-Table AES چلتا ہے؛ یہ متعدد چوڑائیوں کے سمریز، `Hasher` انکریمنٹل ہیشنگ، اور `seek` / `fork` کی حمایت کرنے والا `Stream` کلا اسٹریم ریڈر فراہم کرتا ہے۔

## استعمال کی مثالیں

`moon.pkg` میں شامل کریں:

```moonbit
import {
  "anydb/api/ihash",
}
```

مختلف بٹ چوڑائیوں کے سمریز کا حساب، انکریمنٹل رائلٹنگ، اور تعیناتی کلا اسٹریمز کا حصول:

```moonbit
// ایک بار میں 64 بٹ اور 256 بٹ سمریز کا حساب
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// انکریمنٹل اسٹریمنگ میں مختلف اسکیلرز اور بائٹ سلائسز کی رائلٹنگ
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// ایسا کلا اسٹریم بنائیں جسے بے ترتیب پوزیشن (seek) اور شاخ (fork) دیا جا سکے
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## انٹرفیس کی وضاحت

### سمریز کا حساب

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: زیرو کاپی `BytesView` قبول کرتی ہیں اور اختیاری طور پر `seed` مقرر کی جا سکتی ہے، مختلف چوڑائیوں کے لِٹل اینڈین سمریز کا حساب لگاتی ہیں
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]` کے لیے زیرو کاپی سمریز انٹرفیس

### انکریمنٹل رائلٹنگ اور اسٹریمنگ کلا

- `Hasher`: `Hasher(seed?)`، `reset()`، `write_byte`، `write_uint16`، `write_uint32`، `write_uint64`، `write_uint128`، `update(view)`، `finalize`، `finalize_uint128`
- `Stream`: `Stream(data, seed?)`، `from_root(root)`، `root()`، `position()`، `seek(pos)`، `fork(label)`، `fill(dst, offset?, length?)`، `fill_uint64(dst, offset?, length?)`، `xor_in_place(buf, offset?, length?)`، `next_uint64()`

## کارکردگی کا جائزہ

${ ./bench.md }

جائزے کا سورس کوڈ اور چارٹنگ اسکریپٹ [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) میں موجود ہیں۔
