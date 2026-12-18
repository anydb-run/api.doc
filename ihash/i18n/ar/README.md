# ihash

مكتبة عالية الأداء للهاش وخوارج التدفق الواحد (XOF) وتدفقات المفاتيح القابلة للقفز، مبنية على دوال AES الدورية وطيات شجرية متعددة المستويات باستخدام SIMD، وتطابق سلوكها بروتوكول Rust [ihash](https://github.com/u220/ihash)، مع ضمان تطابق مخرجات البتات عبر جميع الأهداف الخلفية.

تستهدف البنية الأصلية (Native) استخدام AES عبر ARMv8 Crypto وVAES/AES-NI على x86_64 AVX-512 (مع التوزيع في وقت التشغيل والتراجع إلى التنفيذ القياسي للمعالجات التي لا تدعم تعليمات الأجهزة)، بينما تفعّل أهداف Wasm استخدام AES القائم على SIMD128 VPERM، وتشغّل أهداف Wasm-GC وJS تنفيذ AES من نوع T-Table بدون تخصيص كومة، كما توفر ملخصات متعددة العرض، وهاش تراكمي عبر `Hasher`، وقارئ تدفق مفاتيح `Stream` يدعم `seek` / `fork`.

## أمثلة على الاستخدام

أضِفها في `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

احسب ملخصات بعرض بتات مختلف، واكتب بشكل تراكمي، واشقّ تدفقات مفاتيح حتمية:

```moonbit
// حساب ملخصات بعرض 64 و256 بت دفعة واحدة
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// كتابة تراكمية كتدفق لأنواع قياسية مختلفة وشرائح بايت
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// إنشاء تدفق مفاتيح يدعم تحديد الموضع عشوائيًا (seek) والتفرع (fork)
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## وصف الواجهات

### حساب الملخصات

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`：تستقبل `BytesView` بدون نسخ مع تحديد `seed` اختياريًا، وتحسب ملخصات بأعرض مختلفة بنظام الترتيب الصغير (little-endian)
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`：واجهتا حساب ملخص بدون نسخ مخصصتان لـ `FixedArray[Byte]`

### الكتابة التراكمية وتدفقات المفاتيح

- `Hasher`: `Hasher(seed?)`، `reset()`، `write_byte`، `write_uint16`، `write_uint32`، `write_uint64`، `write_uint128`، `update(view)`، `finalize`، `finalize_uint128`
- `Stream`: `Stream(data, seed?)`، `from_root(root)`، `root()`، `position()`، `seek(pos)`، `fork(label)`، `fill(dst, offset?, length?)`، `fill_uint64(dst, offset?, length?)`، `xor_in_place(buf, offset?, length?)`، `next_uint64()`

## تقييم الأداء

${ ./bench.md }

راجع [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) للاطلاع على كود التقييم وسكربتات رسم البيانيات.
