# blake3

BLAKE3 क्रिप्टोग्राफिक हॅशिंग आणि ब्लॉक-विभाजित मर्कल उपवृक्ष पडताळणीसाठीची लायब्ररी; इंटरफेस आणि वर्तन Rust मधील [b3_tree](https://github.com/u220/b3_tree) विनंशनाशी सुसंगत आहे.

एकदाची हॅशिंग, स्ट्रीमिंग वृद्धिशील सारांश, XOF इच्छित-लांबी विस्तारित आउटपुट, की-आधारित संदेश प्रमाणीकरण, संदर्भ-कीवरून की निष्पादन, प्रत्येक ब्लॉकच्या उप-हॅशसाठी कॉलबॅक आणि स्ट्रीमिंग ब्लॉक विलीनीकरण (`Merger`) यांना समर्थन देते. Native लक्ष्यांसाठी ARMv8 NEON आणि x86_64 AVX-512F+BW / AVX2 रनटाइम-वितरण C एक्सटेंशन सक्षम केले जाते; Wasm लक्ष्यांसाठी SIMD128 समांतर संपीडन सक्षम केले जाते; Wasm-GC आणि JS लक्ष्यांसाठी शून्य-अलोकेशन स्केलर-रजिस्टर अंमलबजावणी चालते.

## वापराचे उदाहरण

`moon.pkg` मध्ये आयात करा:

```moonbit
import {
  "anydb/api/blake3",
}
```

मानक सारांश, की-हॅश आणि ब्लॉक-आधारित वृद्धिशील विलीनीकरणाची गणना:

```moonbit
// मानक एकदाची हॅशिंग आणि स्लाइस हॅशिंग
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// की प्रमाणीकरण आणि संदर्भ-की व्युत्पन्नीकरण
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// प्रत्येक ब्लॉकचा उप-हॅश एकदाच आउटपुट करा; ब्रेकपॉइंट-पुनरारंभ आणि ब्लॉक-स्तरीय पडताळणीसाठी वापरले जाते
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// ऑफसेटवरील एका डेटा ब्लॉकचा उप-हॅश स्वतंत्रपणे मोजा, त्यानंतर क्रमबद्ध विलीनीकरणाने मूळ हॅश पुनर्स्थापित करा
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

स्ट्रीमिंग वृद्धिशील हॅशिंग, प्रत्येक ब्लॉकच्या उप-हॅशसाठी कॉलबॅक आणि स्ट्रीमिंग मूळ-हॅश विलीनीकरण:

```moonbit
// मानक स्ट्रीमिंग लेखन आणि विस्तारित आउटपुट (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// स्ट्रीममध्ये लिहा आणि ब्लॉक-सीमांवर उप-हॅश कॉलबॅक सक्रिय करा
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// स्ट्रीमिंग विलीनीकरकाचा वापर करून उप-हॅश क्रमाने पुश करून मूळ हॅश पुनर्स्थापित करा
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## इंटरफेस स्पष्टीकरण

### मूलभूत सारांश आणि की मोड

- `empty_hash()`: रिक्त इनपुटशी संबंधित मानक BLAKE3 सारांश परत करते
- `hash(data)`: `BytesView` चा मानक सारांश मोजते
- `hash_xof(data, out_len)`: निर्दिष्ट बाइट लांबीचा विस्तार्य आउटपुट सारांश तयार करते
- `keyed_hash(key, data)`: की वापरून BLAKE3-MAC मोजते
- `derive_key(context, key_material)`: डोमेन-विभाजन संदर्भ स्ट्रिंग आधारे की निष्पादित करते
- `hash_uint64_block(m0, ..., m15, block_len)`: संदेश रजिस्टरमध्ये भरलेल्या एका ब्लॉकवर शून्य-अलोकेशन संपीडन करून लिटल-एंडियन क्रमातील पहिले 64 बिट पूर्णांक परत करते

### ब्लॉक-विभाजित उपवृक्ष आणि समांतर विलीनीकरण

- `hash_with(data, on_block, block_size?)`: 2 च्या घातांकांनुसार ब्लॉक-आकाराने प्रत्येक `(offset, block_len, sub_hash)` आउटपुट करून मूळ हॅश परत करते
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` ट्युपल परत करते
- `part_hash(offset, is_only, data, block_size?)`: `offset` ने संरेखित केलेल्या एका ब्लॉकमधील डेटाचा उप-हॅश स्वतंत्रपणे मोजते (एकूण लांबी एका ब्लॉकपेक्षा जास्त नसल्यास `is_only = true` सेट करा)
- `merge_root(hashes)`: क्रमबद्ध उप-हॅशे एकदाच विलीन करून मूळ सारांश पुनर्स्थापित करते
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`; उप-हॅशे स्ट्रीमिंग वृद्धिशीलपणे विलीन करते

### स्ट्रीमिंग इन्क्रीमेंटल गणना आणि कॉन्स्टंट्स

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: विविध प्रकारचे स्ट्रीमिंग हॅशर तयार करते
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: `BytesView` डेटा वृद्धिशीलपणे जोडते, सारांश काढते किंवा स्थिती रीसेट करते
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: मानक लांबीचे स्थिरांक
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`; `message()` पद्धत प्रदान करते

## कार्यक्षमता मूल्यमापन

${ ./bench.md }

मूल्यमापन सोर्स कोड आणि आलेखन स्क्रिप्टसाठी [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) पहा.
