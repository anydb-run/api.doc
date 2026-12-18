# blake3

BLAKE3 የክሪፖግራፊክ ሃሽ እና በክፍሎች የMerkle ንዝር ማረጋገጫ ላይብረሪ፣ መተግበሪያውና ተግባሩ Rust [b3_tree](https://github.com/u220/b3_tree) መስፈርትን ይስማማል።

አንድ ጊዜ ሃሽ፣ በፍሰት የሚጨመር ማጠቃለያ

## የአጠቃቀም ምሳሌ

በ `moon.pkg` ውስጥ ያስገቡ፦

```moonbit
import {
  "anydb/api/blake3",
}
```

መደበኛ ማጠቃለያን፣ የቁልፍ ሃሽን እና በቁርጥራጭ ቅጥያ ለቀላል ማዋሃድ ስላሉ፦

```moonbit
// መደበኛ አንድ-ጊዜ ሃሽ እና የቁርጥራጭ ሃሽ
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// የቁልፍ ማረጋገጫ እና ከአውድ የቁልፍ ማውጣት
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// ለእያንዳንዱ ቁርጥራጭ ንዑስ ሃሽ አንድ ጊዜ ያሳወቃል፤ ለመቋረጥና መቀጠል እና ለቁርጥራጭ ማረጋገጫ የሚያገለግል
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// በማፈንገጫ አካባቢ የሚገኘውን የመረጃ ቁርጥራጭ ንዑስ ሃሽ በግላ ለራሱ ያሰላል፣ ከዚያም በቅደም ተከተል በማዋሃድ የሥር ሃሽን ይመልሳል
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

የፍሰት ቅጥያ ሃሽ፣ ለእያንዳንዱ ቁርጥራጭ ንዑስ ሃሽ ቅርጻቶች እና የፍሰት ሥር ማዋሃድ፦

```moonbit
// መደበኛ የፍሰት ጽሕፈት እና የተስፋፋ ውጤት (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// በፍሰት ጽሕፈት እና በቁርጥራጭ ወሰን ላይ ንዑስ ሃሽ ቅርጻቶችን ያነሳል
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// የፍሰት ማዋሃድ መሣሪያን በመጠቀም ንዑስ ሃሾችን በቅደም ተከተል በማስገባት የሥር ሃሽን ይመልሳል
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## የመገናኛ መግለጫ

### መሠረታዊ ማጠቃለያ እና የቁልፍ አቀራረብ

- `empty_hash()`፦ ከባዶ ግብዓት ጋር የሚዛመደውን መደበኛ BLAKE3 ማጠቃለያ ይመልሳል
- `hash(data)`፦ የ `BytesView` መደበኛ ማጠቃለያ ያሰላል
- `hash_xof(data, out_len)`፦ የተወሰነ የባይት ርዝመት ያለውን የተስፋፋ ውጤት ማጠቃለያ ይፍጠራል
- `keyed_hash(key, data)`፦ ቁልፍ በመጠቀም BLAKE3-MAC ያሰላል
- `derive_key(context, key_material)`፦ በዓይነት ለይቶ የሚያገለግሉ አውድ ፊደላት ላይ በመመስረት ቁልፍ ያውጣል
- `hash_uint64_block(m0, ..., m15, block_len)`፦ በመልእክት መዝገቦች ውስጥ ጫኖታል ያለውን አንድ ቁርጥራጭ ምንም ተጨማሪ ቦታ ሳይይዝ ማጠቃለያ ያከናውናል፣ ከዚያም በሊትል-ኢንዲያን ቅደም ተከተል የመጀመሪያዎቹን 64 ቢት ኢንቲጀር ይመልሳል

### የቁርጥራጭ ንዑስ ዛፎች እና ትይዩ ማዋሃድ

- `hash_with(data, on_block, block_size?)`፦ በ 2 ሃይል የሚገለጽ የቁርጥራጭ መጠን ሁኔታ ሁሉንም ቁርጥራጮችን በመግመት `(offset, block_len, sub_hash)`ን ያሳወቃል፣ የሥር ሃሽንም ይመልሳል
- `hash_blocks(data, block_size?)`፦ `(root_hash, block_hashes)` ቱፕል ይመልሳል
- `part_hash(offset, is_only, data, block_size?)`፦ ከ `offset` ጋር የተስተካከለበት ሙሉ ቦታ ላይ ያለውን የአንድ ቁርጥራጭ መረጃ ንዑስ ሃሽ በግላ ለራሱ ያሰላል (ጠቅላላው ርዝመት ከአንድ ቁርጥራጭ ርዝመት እንግዲያዬ ካልበልጠው ጊዜ `is_only = true` ያድርጉ)
- `merge_root(hashes)`፦ በቅደም ተከተል የተዘረዘሩትን የእያንዳንዱ ቁርጥራጭ ንዑስ ሃሾችን አንድ ጊዜ በማዋሃድ የሥር ማጠቃለያን ይመልሳል
- `Merger`፦ `Merger()`፣ `push(sub_hash)`፣ `finalize()`፣ `reset()`፣ `count()`፣ `is_empty()`፤ ንዑስ ሃሾችን በፍሰት እና በቅጥያ ማዋሃድ

### የፍሰት ቅጥያ ስሌት እና ቋሚዎች

- `Hasher(block_size?)`፣ `Hasher::keyed(key, block_size?)`፣ `Hasher::derive_key(context, block_size?)`፣ `Hasher::with_callback(on_block, block_size?)`፦ የተለያዩ የፍሰት ሃሽ አዳኞችን ይገንባሉ
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`፦ የ `BytesView` መረጃን ቅጥያ ሁኔታ ላይ ይጨምራሉ፣ ማጠቃለያን ያውጣሉ ወይም ሁኔታውን ይመለሳሉ
- `OUT_LEN`፣ `KEY_LEN`፣ `CHUNK_LEN`፣ `MIN_SIZE`፦ መደበኛ የርዝመት ቋሚዎች
- `Blake3Error`፦ `InvalidBlockSize`፣ `InvalidOffset`፣ `InvalidLength`፣ `message()` ዘዴ ያቀርባል

## የአፈጻጸም ግምገማ

${ ./bench.md }

የግምገማው የመነሻ ኮድ እና የስእል ማውጫ ስክሪፕቶች በ [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) ይገኛሉ።
