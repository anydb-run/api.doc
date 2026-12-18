# blake3

BLAKE3 क्राइप्टोग्राफिक ह्यास र चङ्कित मर्कल उपवृक्ष सत्यापन पुस्तकालय, इन्टरफेस र व्यवहार Rust [b3_tree](https://github.com/u220/b3_tree) विनिर्देशसँग समान।

एकल ह्यासिङ, प्रवाही बृद्धिमान सङ्कलन, XOF मनपरी लम्बाइ विस्तारित आउटपुट, कुञ्जीसहित सन्देश प्रमाणीकरण, संदर्भ कुञ्जी व्युत्पत्ति, प्रति-ब्लक उप-ह्यास प्रतिक्रिया र प्रवाही चङ्कित मर्जिङ (`Merger`) सहायता गर्छ, Native लक्ष्यमा ARMv8 NEON र x86_64 AVX-512F+BW / AVX2 रनटाइम डिस्प्याच C विस्तार सक्रिय गर्छ, Wasm लक्ष्यमा SIMD128 समाङ्गमिक कम्प्रेसन सक्रिय गर्छ, Wasm-GC र JS लक्ष्यमा शून्य-असाइनमेन्ट स्केलर रेजिस्टर कार्यान्वयन चलाउँछ।

## प्रयोग उदाहरण

`moon.pkg` मा समावेश गर्नुहोस्:

```moonbit
import {
  "anydb/api/blake3",
}
```

मानक सङ्कलन, कुञ्जी ह्यास र चङ्क-आधारित बृद्धिमान मर्जिङ गणना गर्नुहोस्:

```moonbit
// मानक एकपटकको ह्यास र स्लाइस ह्यास
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// कुञ्जी प्रमाणीकरण र सन्दर्भ कुञ्जी व्युत्पत्ति
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// एकल आउटपुट प्रति-ब्लक उप-ह्यास, ब्रेकपॉइन्ट रिजुमे र चङ्क सत्यापनका लागि
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// स्वतन्त्र रूपमा offset स्थानमा एकाएक डेटा ब्लकको उप-ह्यास गणना गरी क्रमबद्ध मर्जबाट रूट ह्यास पुनर्स्थापना गर्नुहोस्
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

प्रवाही बृद्धिमान ह्यासिङ, प्रति-ब्लक उप-ह्यास प्रतिक्रिया र प्रवाही रूट मर्जिङ:

```moonbit
// मानक स्ट्रिमिङ लेखन र विस्तारित आउटपुट (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// प्रवाही लेखन र ब्लक सिमानामा उप-ह्यास प्रतिक्रिया प्रेरित गर्नुहोस्
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// प्रवाही मर्जर प्रयोग गरेर उप-ह्यास क्रमबद्ध रूपमा पुश गरी रूट ह्यास पुनर्स्थापना गर्नुहोस्
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## इन्टरफेस विवरण

### आधारभूत सारांश र कुञ्जी मोड

- `empty_hash()`: खाली इनपुटका लागि मानक BLAKE3 सङ्कलन फर्काउँछ
- `hash(data)`: `BytesView` को मानक सङ्कलन गणना गर्छ
- `hash_xof(data, out_len)`: निर्दिष्ट बाइट लम्बाइको विस्तार्य आउटपुट सारांश उत्पन्न गर्छ
- `keyed_hash(key, data)`: कुञ्जी प्रयोग गरी BLAKE3-MAC गणना गर्छ
- `derive_key(context, key_material)`: क्षेत्र-वियोजन संदर्भ साँचेप्रति कुञ्जी व्युत्पत्ति गर्छ
- `hash_uint64_block(m0, ..., m15, block_len)`: संदेश रेजिस्टरमा लोड गरिएको एकाएक ब्लकमा शून्य-असाइनमेन्ट कम्प्रेसन गरी लिली-एन्डियन अर्डरमा पहिलो ६४-बिट पूर्णांक फर्काउँछ

### चङ्कित उपवृक्ष र समाङ्गमिक मर्जिङ

- `hash_with(data, on_block, block_size?)`: २ को घात चङ्क आकारमा चल्दै प्रति-ब्लक `(offset, block_len, sub_hash)` आउटपुट गरी रूट ह्यास फर्काउँछ
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` टुपल फर्काउँछ
- `part_hash(offset, is_only, data, block_size?)`: `offset` संरेखित स्थानमा एकाएक ब्लक डेटाको उप-ह्यास स्वतन्त्र रूपमा गणना गर्छ (कुल लम्बाइ एकाएक ब्लकभन्दा बढी नभएकोमा `is_only = true` सेट गर्नुहोस्)
- `merge_root(hashes)`: क्रमबद्ध प्रति-ब्लक उप-ह्यास एकल मर्ज गरी रूट सङ्कलन पुनर्स्थापना गर्छ
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, प्रवाही बृद्धिमान उप-ह्यास मर्जिङ

### स्ट्रिमिङ इन्क्रिमेन्टल गणना र स्थिराङ्कहरू

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: विभिन्न प्रवाही ह्यासर निर्माण गर्नुहोस्
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: `BytesView` डेटा बृद्धिमान रूपमा जोड्नुहोस्, सङ्कलन निकाल्नुहोस् वा अवस्था रिसेट गर्नुहोस्
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: मानक लम्बाइ स्थिरांक
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, `message()` विधि प्रदान गर्छ

## कार्यसम्पादन मूल्याङ्कन

${ ./bench.md }

मूल्याङ्कन स्रोत कोड र चित्रण स्क्रिप्ट [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) मा हेर्नुहोस्।
