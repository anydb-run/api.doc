# ihash

AES राउंड फंक्शन आणि बहुस्तरी SIMD ट्री-फोल्डिंगवर आधारित उच्च-गती हॅशिंग, XOF आणि जंप-केबल की-स्ट्रीम लायब्ररी; वर्तन Rust [ihash](https://github.com/u220/ihash) प्रोटोकॉलशी सुसंगत असून, प्रत्येक बॅकएंड लक्ष्याच्या आउटपुट बिट्स समान आहेत.

Native लक्ष्यांसाठी ARMv8 Crypto AES आणि x86_64 AVX-512 VAES / AES-NI वापरले जातात (रनटाइममध्ये वितरित; स्केलर रिटर्न-बॅक हार्डवेअर निर्देश नसलेल्या प्रोसेसरसह सुसंगत), Wasm लक्ष्यांसाठी SIMD128 VPERM AES सक्रिय केले जाते, तर Wasm-GC आणि JS लक्ष्यांसाठी शून्य-हीप-अलोकेशन T-Table AES चालते; विविध रुंदीच्या समरी, `Hasher` इंक्रीमेंटल हॅशिंग आणि `seek` / `fork` समर्थन असलेला `Stream` की-स्ट्रीम रीडर प्रदान होते.

## वापराचे उदाहरण

`moon.pkg` मध्ये आयात करा:

```moonbit
import {
  "anydb/api/ihash",
}
```

विविध बिट-रुंदीच्या समरींची गणना, इंक्रीमेंटल लेखन आणि निश्चित की-स्ट्रीम तयार करणे:

```moonbit
// एका वेळी 64-बिट आणि 256-बिट समरीची गणना
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// विविध स्केलर आणि बाइट स्लाइसचे इंक्रीमेंटल स्ट्रीम लेखन
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// यादृच्छिकपणे स्थानबद्ध (seek) आणि शाखायित (fork) करता येणारा की-स्ट्रीम तयार करणे
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## इंटरफेस स्पष्टीकरण

### समरी गणना

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: शून्य-कॉपी `BytesView` स्वीकारून आणि ऐच्छिक `seed` निर्दिष्ट करून विविध रुंदीच्या लिटल-एंडियन समरीची गणना
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: `FixedArray[Byte]` साठी शून्य-कॉपी समरी इंटरफेस

### इंक्रीमेंटल लेखन आणि स्ट्रीमिंग की

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## कार्यक्षमता मूल्यांकन

${ ./bench.md }

मूल्यांकन स्रोद-कोड आणि आलेख-स्क्रिप्ट [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench) मध्ये पाहता येतात.
