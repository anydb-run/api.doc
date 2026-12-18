# blake3

BLAKE3 క్రిప్టోగ్రఫీ హ్యాష్ మరియు చాంక్-ఆధారిత మర్కెల్ ఉపవృక్ష ధృవీకరణ లైబ్రరీ, ఇంటర్‌ఫేస్‌లూ ప్రవర్తనలూ Rust [b3_tree](https://github.com/u220/b3_tree) నియమానికి సరిపోతుంది.

ఒకసారి-హ్యాష్, స్ట్రిమింగ్ పెరివర్ధన డైజెస్ట్, XOF యాదృచ్ఛిక పొడవు విస్తృత-ఔట్‌పుట్, కీ-సంబంధిత సందేశ-ధృవీకరణ, సందర్భ-కీ-ఉద్గమన, ప్రతి-చాంక్ ఉప-హ్యాష్-కాల్‌బ్యాక్ మరియు స్ట్రిమింగ్ చాంక్-మర్జింగ్ (`Merger`) వాటిని మద్దతిస్తుంది. Native లక్ష్యాలలో ARMv8 NEON మరియు x86_64 AVX-512F+BW / AVX2 రన్‌టైమ్ డిస్పాచ్ C విస్తరణలు, Wasm లక్ష్యాలలో SIMD128 సమాంతర సంకోచం, Wasm-GC మరియు JS లక్ష్యాలలో జీరో-అలొకేషన్ స్కేలార్ రిజిస్టర్ అమలు వాటిని అమలుచేస్తుంది.

## ఉపయోగ ఉదాహరణలు

`moon.pkg` లో చేర్చండి:

```moonbit
import {
  "anydb/api/blake3",
}
```

ప్రామాణిక డైజెస్ట్, కీ-హ్యాష్ మరియు చాంక్-ఆధారిత పెరివర్ధన మర్జింగ్‌ను గణించడానికి:

```moonbit
// ప్రామాణిక ఒక-సారి హాష్ మరియు స్లీస్ హాష్
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// కీ ధృవీకరణ మరియు సందర్భ కీ వాహనం
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// ప్రతి చాంక్ ఉప-హ్యాష్‌ను ఒకసారి ఔట్‌పుట్ చేస్తుంది, బ్రేక్‌పాయింట్-రిసూమ్ మరియు చాంక్-ధృవీకరణకు ఉపయోగపడుతుంది
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// ఆఫ్‌సెట్ వద్ద ఉన్న ఒకే డేటా-చాంక్ ఉప-హ్యాష్‌ను స్వతంత్రంగా గణించి, క్రమంలో మర్జ్ చేసి రూట్-హ్యాష్‌ను పునరుద్ధరించండి
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

స్ట్రిమింగ్ పెరివర్ధన హ్యాష్, ప్రతి-చాంక్ ఉప-హ్యాష్-కాల్‌బ్యాక్ మరియు స్ట్రిమింగ్ రూట్-మర్జింగ్:

```moonbit
// ప్రామాణిక స్ట్రీమింగ్ రాయడం మరియు విస్తరిత output (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// స్ట్రిమ్-రైటింగ్ ద్వారా చాంక్-సరిహద్దుల వద్ద ఉప-హ్యాష్-కాల్‌బ్యాక్‌ను ప్రేరేపిస్తుంది
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// స్ట్రిమింగ్-మర్జర్ ఉపయోగించి ఉప-హ్యాష్‌లను క్రమంలో పుష్ చేసి రూట్-హ్యాష్‌ను పునరుద్ధరించండి
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## ఇంటర్‌ఫేస్ వివరణ

### ప్రాథమిక digest మరియు కీ మోడ్

- `empty_hash()`: ఖాళీ ఇన్‌పుట్‌కు ప్రామాణిక BLAKE3 డైజెస్ట్‌ను తిరిగి ఇస్తుంది
- `hash(data)`: `BytesView` ప్రామాణిక డైజెస్ట్‌ను గణిస్తుంది
- `hash_xof(data, out_len)`:నిర్దిష్ట బైట్ పొడవుకు విస్తరిత output digest ను సృష్టిస్తుంది
- `keyed_hash(key, data)`: కీ ఉపయోగించి BLAKE3-MAC గణిస్తుంది
- `derive_key(context, key_material)`: డొమైన్-వ్యత్యయ సందర్భ-వాక్యం ఆధారంగా కీని ఉద్గమిస్తుంది
- `hash_uint64_block(m0, ..., m15, block_len)`: సందేశం రిజిస్టర్లలో లోడ్ చేయబడిన ఒకే చాంక్‌పై జీరో-అలొకేషన్ సంకోచం చేసి లిట్టిల్-ఎండ్ యాన్ మొదటి 64-బిట్ పూర్ణాంకాన్ని తిరిగి ఇస్తుంది

### చాంక్-ఉపవృక్షాలు మరియు సమాంతర మర్జింగ్

- `hash_with(data, on_block, block_size?)`: 2 యొక్క శక్తి చాంక్-పరిమాణంతో ప్రతి చాంక్ `(offset, block_len, sub_hash)` ను ఔట్‌పుట్ చేసి రూట్-హ్యాష్‌ను తిరిగి ఇస్తుంది
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` ట్యూపుల్‌ను తిరిగి ఇస్తుంది
- `part_hash(offset, is_only, data, block_size?)`: `offset` సమన్వయ-స్థానంలో ఉన్న ఒకే చాంక్ డేటా ఉప-హ్యాష్‌ను స్వతంత్రంగా గణిస్తుంది (మొత్తం పొడవు ఒకే చాంక్‌ను అధిగమించనప్పుడు `is_only = true` చేయాలి)
- `merge_root(hashes)`: క్రమబద్ధీకరించిన ప్రతి-చాంక్ ఉప-హ్యాష్‌లను ఒకసారి మర్జ్ చేసి రూట్-డైజెస్ట్‌ను పునరుద్ధరిస్తుంది
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`, స్ట్రిమింగ్ పెరివర్ధన ఉప-హ్యాష్ మర్జింగ్

### స్ట్రీమింగ్ ఇంక్రిమెంటల్ గణన మరియు స్థిరాంకాలు

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: వివిధ స్ట్రిమింగ్ హ్యాషర్‌లను నిర్మించడానికి
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: `BytesView` డేటాను పెరివర్ధనంగా జోడించడం, డైజెస్ట్ తీసుకోవడం లేదా స్థితిని రీసెట్ చేయడం
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: ప్రామాణిక పొడవు స్థిరాంకాలు
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`, `message()` పద్ధతిని అందిస్తుంది

## పనితీరు మూల్యాంకనం

${ ./bench.md }

అవలోకనం కోడ్ మరియు గ్రాఫ్-స్క్రిప్టులు [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) లో ఉన్నాయి.
