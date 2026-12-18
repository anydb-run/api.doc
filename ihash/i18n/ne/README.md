# ihash

AES राउन्ड फलन र बहुस्तरीय SIMD ट्री-फोल्डिङमा आधारित उच्चगतिकीय ह्यास, XOF तथा जम्प-सकिने कुञ्जी-प्रवाह लाइब्रेरी; यसको व्यवहार Rust [ihash](https://github.com/u220/ihash) प्रोटोकलसँग मेल खान्छ र प्रत्येक ब्याकएन्ड लक्ष्यको आउटपुट बिटहरू समान हुन्छन्।

Native लक्ष्यहरूले ARMv8 Crypto AES र x86_64 AVX-512 VAES / AES-NI प्रयोग गर्छन् (रनटाइम वितरण, हार्डवेयर निर्देश नभएका प्रोसेसरका लागि स्केलर फलब्याक), Wasm लक्ष्यले SIMD128 VPERM AES सक्रिय गर्छ, Wasm-GC र JS लक्ष्यहरूले शून्य-हिप-अलोकेसन T-Table AES चलाउँछन्, र बहु-चौडाइ समरी, `Hasher` इन्क्रिमेन्टल ह्यासिङ, र `seek` / `fork` समर्थन गर्ने `Stream` कुञ्जी-प्रवाह रिडर प्रदान गर्छन्।

## प्रयोग उदाहरण

`moon.pkg` मा समावेश गर्नुहोस्:

```moonbit
import {
  "anydb/api/ihash",
}
```

विभिन्न बिट-चौडाइका समरीहरू गणना गर्नुहोस्, इन्क्रिमेन्टल लेखन र निश्चित कुञ्जी-प्रवाह व्युत्पन्न गर्नुहोस्:

```moonbit
// एकैपटक 64-बिट र 256-बिट समरीहरू गणना गर्नुहोस्
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// विभिन्न स्केलर र बाइट स्लाइसहरूलाई इन्क्रिमेन्टल प्रवाहमा लेख्नुहोस्
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// यादृच्छिक स्थान निर्धारण (seek) र शाखा (fork) गर्न सकिने कुञ्जी-प्रवाह सिर्जना गर्नुहोस्
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## अन्तरफलक विवरण

### समरी गणना

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: जीरो-कपी `BytesView` स्वीकार गरी वैकल्पिक रूपमा `seed` निर्दिष्ट गर्न सकिन्छ, र विभिन्न चौडाइका लिटिल-एन्डियन समरीहरू गणना गर्छ
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]` का लागि जीरो-कपी समरी अन्तरफलक

### इन्क्रिमेन्टल लेखन र प्रवाह-आधारित कुञ्जी

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## कार्यसम्पादन मूल्याङ्कन

${ ./bench.md }

मूल्याङ्कनको सोर्स कोड र चार्ट बनाउने स्क्रिप्टहरू [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) मा उपलब्ध छन्।
