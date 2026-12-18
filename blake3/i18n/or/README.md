# blake3

BLAKE3 କ୍ରିପ୍ଟୋଗ୍ରାଫିକ୍ ହ୍ୟାଶ୍ ଓ ବ୍ଲକ୍-ଆଧାରିତ Merkle ଉପବୃକ୍ଷ ଯାଞ୍ଚ ଲାଇବ୍ରେରି, ଇଣ୍ଟରଫେସ୍ ଓ ଆଚରଣ Rust [b3_tree](https://github.com/u220/b3_tree) ସ୍ପେସିଫିକେସନ୍ ସହ ସୁସଙ୍ଗତ।

ଏକକଥରେ ହ୍ୟାଶ୍, ଷ୍ଟ୍ରିମ୍ ଇନ୍କ୍ରିମେଣ୍ଟାଲ୍ ସାରାଂଶ, XOF ଇଚ୍ଛାଧୀନ ଦୈର୍ଘ୍ୟ ବିସ୍ତାରିତ ଆଉଟପୁଟ୍, କୀ-ଆଧାରିତ ସନ୍ଦେଶ ପ୍ରମାଣୀକରଣ, କଣ୍ଟେକ୍ସ୍ଟ କୀ ବ୍ୟୁତ୍ପତ୍ତି, ପ୍ରତି-ବ୍ଲକ୍ ଉପ-ହ୍ୟାଶ୍ କଲ୍‌ବ୍ୟାକ୍ ଓ ଷ୍ଟ୍ରିମ୍ ବ୍ଲକ୍ ମର୍ଜିଂ (`Merger`)କୁ ସମର୍ଥନ କରେ, Native ଟାର୍ଗେଟ୍‌ରେ ARMv8 NEON ଓ x86_64 AVX-512F+BW / AVX2 ରନ୍‌ଟାଇମ୍ ପାଇଁ C ଏକ୍ସଟେନ୍ସନ୍ ବଣ୍ଟନ କରେ, Wasm ଟାର୍ଗେଟ୍‌ରେ SIMD128 ସମାନ୍ତରାଳ ସଂକୋଚନ ସକ୍ରିୟ କରେ, Wasm-GC ଓ JS ଟାର୍ଗେଟ୍‌ରେ ଶୂନ୍ୟ-ଆଲୋକନ ସ୍କେଲାର୍ ରେଜିଷ୍ଟର୍ କାର୍ଯ୍ୟାନ୍ୱୟନ ଚାଲେ।

## ବ୍ୟବହାର ଉଦାହରଣ

`moon.pkg` ରେ ଇମ୍ପୋର୍ଟ କରନ୍ତୁ:

```moonbit
import {
  "anydb/api/blake3",
}
```

ମାନକ ସାରାଂଶ, କୀ-ହ୍ୟାଶ୍ ଓ ବ୍ଲକ୍-ଆଧାରିତ ଇନ୍କ୍ରିମେଣ୍ଟାଲ୍ ମର୍ଜିଂ ଗଣନା କରନ୍ତୁ:

```moonbit
// ମାନକ ଏକକଥରେ ହ୍ୟାଶ୍ ଓ ସ୍ଲାଇସ୍ ହ୍ୟାଶ୍
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// କୀ ପ୍ରମାଣୀକରଣ ଓ କଣ୍ଟେକ୍ସ୍ଟ କୀ ବ୍ୟୁତ୍ପତ୍ତି
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// ଏକକଥରେ ପ୍ରତି-ବ୍ଲକ୍ ଉପ-ହ୍ୟାଶ୍ ଆଉଟପୁଟ୍, ବ୍ରେକ୍‌ପଏଣ୍ଟରୁ ପୁନଃଚାଲୁ ଓ ବ୍ଲକ୍ ଯାଞ୍ଚ ପାଇଁ
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// ଅଫସେଟ୍ରେ ଏକକ ଡାଟା ବ୍ଲକ୍‌ର ଉପ-ହ୍ୟାଶ୍ ସ୍ୱାଧୀନ ଭାବେ ଗଣନା କରି, ତା'ପରେ କ୍ରମବଦ୍ଧ ମର୍ଜିଂ ଦ୍ୱାରା ରୁଟ୍ ହ୍ୟାଶ୍ ପୁନରୁଦ୍ଧାର
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

ଷ୍ଟ୍ରିମ୍ ଇନ୍କ୍ରିମେଣ୍ଟାଲ୍ ହ୍ୟାଶ୍, ପ୍ରତି-ବ୍ଲକ୍ ଉପ-ହ୍ୟାଶ୍ କଲ୍‌ବ୍ୟାକ୍ ଓ ଷ୍ଟ୍ରିମ୍ ରୁଟ୍ ମର୍ଜିଂ:

```moonbit
// ମାନକ ଷ୍ଟ୍ରିମ୍ ଲେଖନ ଓ ବିସ୍ତାରିତ ଆଉଟପୁଟ୍ (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// ଷ୍ଟ୍ରିମ୍ ଲେଖନ ଏବଂ ବ୍ଲକ୍ ସୀମାରେ ଉପ-ହ୍ୟାଶ୍ କଲ୍‌ବ୍ୟାକ୍ ସକ୍ରିୟ କରନ୍ତୁ
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// ଷ୍ଟ୍ରିମ୍ ମର୍ଜର୍ ବ୍ୟବହାର କରି କ୍ରମାନୁସାରେ ଉପ-ହ୍ୟାଶ୍ ଠେଲି ରୁଟ୍ ହ୍ୟାଶ୍ ପୁନରୁଦ୍ଧାର
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## ଇଣ୍ଟରଫେସ୍ ବିବରଣୀ

### ମୌଳିକ ସାରାଂଶ ଓ କୀ ମୋଡ୍

- `empty_hash()`: ଖାଲି ଇନ୍ପୁଟ୍‌ର ସମତୁଲ୍ୟ ମାନକ BLAKE3 ସାରାଂଶ ଫେରାଏ
- `hash(data)`: `BytesView` ର ମାନକ ସାରାଂଶ ଗଣନା କରେ
- `hash_xof(data, out_len)`: ନିର୍ଦ୍ଦିଷ୍ଟ ବାଇଟ୍ ଦୈର୍ଘ୍ୟର ବିସ୍ତାରିତ ଆଉଟପୁଟ୍ ସାରାଂଶ ସୃଷ୍ଟି କରେ
- `keyed_hash(key, data)`: କୀ ବ୍ୟବହାର କରି BLAKE3-MAC ଗଣନା କରେ
- `derive_key(context, key_material)`: ଡୋମେନ୍-ସେପାରେସନ୍ କଣ୍ଟେକ୍ସ୍ଟ ଷ୍ଟ୍ରିଙ୍ଗ୍ ଆଧାରରେ କୀ ବ୍ୟୁତ୍ପନ୍ନ କରେ
- `hash_uint64_block(m0, ..., m15, block_len)`: ସନ୍ଦେଶ ରେଜିଷ୍ଟର୍‌ରେ ସ୍ଥାପନ କରାଯାଇଥିବା ଏକକ ବ୍ଲକ୍‌ର ଶୂନ୍ୟ-ଆଲୋକନ ସଂକୋଚନ କରି ଲିଟିଲ୍-ଏଣ୍ଡିଆନ୍ କ୍ରମର ପ୍ରଥମ 64-ବିଟ୍ ପୂର୍ଣ୍ଣାଙ୍କ ଫେରାଏ

### ବ୍ଲକ୍-ଆଧାରିତ ଉପବୃକ୍ଷ ଓ ସମାନ୍ତରାଳ ମର୍ଜିଂ

- `hash_with(data, on_block, block_size?)`: 2 ଚୁକ୍ତି ବ୍ଲକ୍ ଆକାରରେ ତ୍ରାତ୍ରା କରି ପ୍ରତି-ବ୍ଲକ୍ `(offset, block_len, sub_hash)` ଆଉଟପୁଟ୍ କରେ ଏବଂ ରୁଟ୍ ହ୍ୟାଶ୍ ଫେରାଏ
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` ଟୁପଲ୍ ଫେରାଏ
- `part_hash(offset, is_only, data, block_size?)`: `offset` ସଂଜାଡ଼ିଥିବା ଏକକ ବ୍ଲକ୍ ଡାଟାର ଉପ-ହ୍ୟାଶ୍ ସ୍ୱାଧୀନ ଭାବେ ଗଣନା କରେ (ମୋଟ ଦୈର୍ଘ୍ୟ ଏକ ବ୍ଲକ୍‌ରୁ ଅଧିକ ନହେଲେ `is_only = true` ସେଟ୍ କରନ୍ତୁ)
- `merge_root(hashes)`: କ୍ରମବଦ୍ଧ ପ୍ରତି-ବ୍ଲକ୍ ଉପ-ହ୍ୟାଶ୍‌କୁ ଏକକଥରେ ମର୍ଜ କରି ରୁଟ୍ ସାରାଂଶ ପୁନରୁଦ୍ଧାର କରେ
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`—ଷ୍ଟ୍ରିମ୍ ଇନ୍କ୍ରିମେଣ୍ଟାଲ୍ ଉପ-ହ୍ୟାଶ୍ ମର୍ଜିଂ

### ଷ୍ଟ୍ରିମ୍ ଇନ୍କ୍ରିମେଣ୍ଟାଲ୍ ଗଣନା ଓ ସ୍ଥିରାଙ୍କ

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: ବିଭିନ୍ନ ପ୍ରକାରର ଷ୍ଟ୍ରିମ୍ ହ୍ୟାଶର୍ ନିର୍ମାଣ କରେ
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: ଇନ୍କ୍ରିମେଣ୍ଟାଲ୍ ଭାବେ `BytesView` ଡାଟା ଯୋଡ଼େ, ସାରାଂଶ ବାହାର କରେ କିମ୍ବା ସ୍ଥିତି ରିସେଟ୍ କରେ
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: ମାନକ ଦୈର୍ଘ୍ୟ ସ୍ଥିରାଙ୍କ
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`; `message()` ମେଥଡ୍ ଯୋଗାଏ

## କାର୍ଯ୍ୟଦକ୍ଷତା ମୂଲ୍ୟାୟନ

${ ./bench.md }

ମୂଲ୍ୟାୟନ ସୋର୍ସ କୋଡ୍ ଓ ଚାର୍ଟ ସ୍କ୍ରିପ୍ଟ ପାଇଁ [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) ଦେଖନ୍ତୁ।
