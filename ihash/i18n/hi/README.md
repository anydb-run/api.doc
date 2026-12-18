# ihash

AES राउंड फ़ंक्शन और मल्टी-लेयर SIMD ट्री-फ़ोल्डिंग पर आधारित हाई-स्पीड हैशिंग, XOF और जम्पेबल की-स्ट्रीम लाइब्रेरी, जो Rust [ihash](https://github.com/u220/ihash) प्रोटोकॉल के व्यवहार से सुसंगत है, सभी बैकएंड टार्गेट पर आउटपुट बिट्स एकसमान हैं।

Native टार्गेट ARMv8 Crypto AES और x86_64 AVX-512 VAES / AES-NI का उपयोग करते हैं (रनटाइम डिस्पैच, हार्डवेयर इंस्ट्रक्शन के अभाव में स्केलर फ़ॉलबैक), Wasm टार्गेट SIMD128 VPERM AES सक्षम करते हैं, और Wasm-GC तथा JS टार्गेट ज़ीरो-हीप-अलोकेशन T-Table AES चलाते हैं। बहु-विड्थ समरी, `Hasher` इनक्रमेंटल हैशिंग और `seek` / `fork` का समर्थन करने वाला `Stream` की-स्ट्रीम रीडर प्रदान किया जाता है।

## उपयोग का उदाहरण

`moon.pkg` में शामिल करें:

```moonbit
import {
  "anydb/api/ihash",
}
```

विभिन्न बिट-विड्थ समरी की गणना, इनक्रमेंटल राइटिंग और डीटरमिनिस्टिक की-स्ट्रीम व्युत्पन्न करें:

```moonbit
// 64-बिट और 256-बिट समरी एक ही बार में की जाए
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// विभिन्न स्केलर और बाइट स्लाइस का इनक्रमेंटल स्ट्रीमिंग राइट
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// रैंडम एक्सेस (seek) और ब्रांच (fork) करने योग्य की-स्ट्रीम बनाएँ
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## इंटरफ़ेस विवरण

### समरी गणना

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: ज़ीरो-कॉपी `BytesView` स्वीकार करता है और वैकल्पिक रूप से `seed` निर्दिष्ट कर सकते हैं, विभिन्न विड्थ की लीटल-एंडियन समरी की गणना करता है
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]` के लिए ज़ीरो-कॉपी समरी इंटरफ़ेस

### इनक्रमेंटल राइटिंग और स्ट्रीमिंग की

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## प्रदर्शन मूल्यांकन

${ ./bench.md }

मूल्यांकन का सोर्स कोड और प्लॉटिंग स्क्रिप्ट [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) में देखें।
