# blake3

BLAKE3 क्रिप्टोग्राफिक हैशिंग और ब्लॉक-वाइज़ मर्कल सबट्री सत्यापन लाइब्रेरी, जिसका इंटरफ़ेस और व्यवहार Rust [b3_tree](https://github.com/u220/b3_tree) स्पेसिफिकेशन के साथ संगत है।

वन-टाइम हैशिंग, स्ट्रीमिंग इंक्रीमेंटल समरी, XOF मनमानी लंबाई एक्सटेंडेड आउटपुट, की-बेस्ड मैसेज ऑथेंटिकेशन, कॉन्टेक्स्ट-बेस्ड की डेरिवेशन, प्रति-ब्लॉक सब-हैश कॉलबैक और स्ट्रीमिंग ब्लॉक मर्जिंग (`Merger`) का समर्थन करता है। Native टारगेट पर ARMv8 NEON और x86_64 AVX-512F+BW / AVX2 रनटाइम-डिस्पैच्ड C एक्सटेंशन सक्षम हैं; Wasm टारगेट पर SIMD128 पैरेलल कंप्रेशन सक्षम है; Wasm-GC और JS टारगेट पर ज़ीरो-अलोकेशन स्केलर-रजिस्टर कार्यान्वयन चलता है।

## उपयोग का उदाहरण

`moon.pkg` में शामिल करें:

```moonbit
import {
  "anydb/api/blake3",
}
```

मानक समरी, की-हैश और ब्लॉक-वाइज़ इंक्रीमेंटल मर्जिंग की गणना करें:

```moonbit
// मानक एक-बार हैशिंग और स्लाइस हैशिंग
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// की-ऑथेंटिकेशन और कॉन्टेक्स्ट की डेरिवेशन
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// प्रत्येक ब्लॉक का सब-हैश वन-टाइम आउटपुट करें, ब्रेकपॉइंट-रिज्यूमे और ब्लॉक-वाइज़ सत्यापन के लिए
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// ऑफ़सेट पर एकल डेटा ब्लॉक का सब-हैश स्वतंत्र रूप से गणना करें, फिर क्रमबद्ध मर्ज द्वारा रूट हैश पुनर्स्थापित करें
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

स्ट्रीमिंग इंक्रीमेंटल हैशिंग, प्रति-ब्लॉक सब-हैश कॉलबैक और स्ट्रीमिंग रूट मर्जिंग:

```moonbit
// मानक स्ट्रीमिंग राइट और विस्तारित आउटपुट (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// स्ट्रीमिंग रूप में लिखें और ब्लॉक बाउंडरी पर सब-हैश कॉलबैक ट्रिगर करें
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// स्ट्रीमिंग मर्जर का उपयोग कर क्रमबद्ध रूप से सब-हैश पुश कर रूट हैश पुनर्स्थापित करें
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## इंटरफ़ेस विवरण

### बुनियादी समरी और की मोड

- `empty_hash()`: खाली इनपुट के अनुरूप मानक BLAKE3 समरी लौटाता है
- `hash(data)`: `BytesView` की मानक समरी की गणना करता है
- `hash_xof(data, out_len)`: निर्दिष्ट बाइट लंबाई का एक्सटेंडेबल आउटपुट समरी उत्पन्न करता है
- `keyed_hash(key, data)`: की का उपयोग कर BLAKE3-MAC की गणना करता है
- `derive_key(context, key_material)`: डोमेन-सेपरेशन कॉन्टेक्स्ट स्ट्रिंग के आधार पर की डेरिव करता है
- `hash_uint64_block(m0, ..., m15, block_len)`: मैसेज रजिस्टर में लोड किए एकल ब्लॉक पर ज़ीरो-अलोकेशन कंप्रेशन करता है और लिटिल-एंडियन क्रम में पहले 64-बिट पूर्णांक लौटाता है

### ब्लॉक-वाइज़ सबट्री और पैरेलल मर्जिंग

- `hash_with(data, on_block, block_size?)`: 2 की घात ब्लॉक आकार के अनुसार प्रत्येक `(offset, block_len, sub_hash)` का आउटपुट करता है और रूट हैश लौटाता है
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` टुपल लौटाता है
- `part_hash(offset, is_only, data, block_size?)`: `offset` पर अलाइंड एकल ब्लॉक डेटा का सब-हैश स्वतंत्र रूप से गणना करता है (कुल लंबाई एक ब्लॉक से अधिक न हो तो `is_only = true` सेट करें)
- `merge_root(hashes)`: क्रमबद्ध प्रति-ब्लॉक सब-हैश को एक ही बार में मर्ज कर रूट समरी पुनर्स्थापित करता है
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()` — सब-हैश का स्ट्रीमिंग इंक्रीमेंटल मर्जिंग करता है

### स्ट्रीमिंग इंक्रीमेंटल गणना और स्थिरांक

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: विभिन्न प्रकार के स्ट्रीमिंग हैशर बनाते हैं
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`：`BytesView` डेटा को क्रमशः जोड़ना, सारांश निकालना या स्थिति रीसेट करना
- `OUT_LEN`、`KEY_LEN`、`CHUNK_LEN`、`MIN_SIZE`：मानक लंबाई स्थिरांक
- `Blake3Error`：`InvalidBlockSize`、`InvalidOffset`、`InvalidLength`，`message()` विधि प्रदान करता है

## प्रदर्शन मूल्यांकन

${ ./bench.md }

मूल्यांकन स्रोत कोड और चार्टिंग स्क्रिप्ट [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) में देखें।
