# blake3

BLAKE3 كرىپتوگرافىيەلىك ھاش ۋە بۆلەكلىك Merkle دەرەخ تارماق تەكشۈرۈش كۇتۇپخانىسى، ئارايۈزى ۋە ھەرىكەت خاراكتېرى Rust [b3_tree](https://github.com/u220/b3_tree) ئۆلچىمى بىلەن ماس كېلىدۇ.

بىر قېتىملىق ھاش، ئېقىملىق قوشۇمچە خۇلاسىلەش، XOF خالىغان ئۇزۇنلۇقتىكى كېڭەيتىلگەن چىقىرىش، ئاچقۇچلۇق ئۇچۇر دەلىللەش، كونتېكست ئاچقۇچىدىن ھاسىل قىلىش، ھەر بىر بۆلەك تارماق ھاشىنى قايتۇرۇش ۋە ئېقىملىق بۆلەك بىرلەشتۈرۈشنى (`Merger`) قوللايدۇ؛ Native نىشانىدا ARMv8 NEON ۋە x86_64 AVX-512F+BW / AVX2 ئىجرا ۋاقتى تارقاتىدىغان C كېڭەيتىلمىلىرىنى قوزغايدۇ، Wasm نىشانىدا SIMD128 پاراللېل سىقىشنى قوزغايدۇ، Wasm-GC ۋە JS نىشانلىرىدا نۆل ئاجرىتىشلىق سكالىر رېگىستىر ئىجرا قىلىدۇ.

## ئىشلىتىش مىسالى

`moon.pkg` ئىچىگە كىرگۈزۈڭ:

```moonbit
import {
  "anydb/api/blake3",
}
```

ئۆلچەملىك خۇلاسانى، ئاچقۇچ ھاشىنى ۋە بۆلەك بويىچە قوشۇمچە بىرلەشتۈرۈشنى ھېسابلاڭ:

```moonbit
// ئۆلچەملىك بىر قېتىملىق ھاش ۋە كېسىك ھاش
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// ئاچقۇچلۇق دەلىللەش ۋە كونتېكست ئاچقۇچىدىن ھاسىل قىلىش
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// ھەر بىر بۆلەك تارماق ھاشىنى بىر قېتىمدا چىقىرىش، ئۈزۈلۈپ قالغان يەردىن داۋاملاشتۇرۇش ۋە بۆلەك تەكشۈرۈشكە ئىشلىتىلىدۇ
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// يۆتكەلگۈچ نۇقتىسىدىكى بىر سانلىق مەلۇمات بۆلىكىنىڭ تارماق ھاشىنى مۇستەقىل ھېسابلاپ، ئاندىن تەرتىپ بويىچە بىرلەشتۈرۈپ ئاساسىي ھاشنى ئەسلىگە كەلتۈرۈش
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

ئېقىملىق قوشۇمچە ھاش، ھەر بىر بۆلەك تارماق ھاشىنى قايتۇرۇش ۋە ئېقىملىق ئاساسىي ھاش بىرلەشتۈرۈش:

```moonbit
// ئۆلچەملىك ئېقىملىق يېزىش ۋە كېڭەيتىلگەن چىقىرىش (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// ئېقىملىق يېزىش ۋە بۆلەك چېگرالىرىدا تارماق ھاش قايتۇرۇشنى قوزغىتىش
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// ئېقىملىق بىرلەشتۈرگۈچ ئارقىلىق تارماق ھاشلارنى تەرتىپ بويىچە كىرگۈزۈپ ئاساسىي ھاشنى ئەسلىگە كەلتۈرۈش
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## ئارايۈز چۈشەندۈرۈشى

### ئاساسىي خۇلاسا ۋە ئاچقۇچ ھالىتى

- `empty_hash()`：بوش كىرگۈزۈشكە ماس كېلىدىغان ئۆلچەملىك BLAKE3 خۇلاسىسىنى قايتۇرىدۇ
- `hash(data)`：`BytesView` نىڭ ئۆلچەملىك خۇلاسىسىنى ھېسابلايدۇ
- `hash_xof(data, out_len)`：بېرىلگەن بايت ئۇزۇنلۇقىدىكى كېڭەيتىلگەن چىقىرىش خۇلاسىسىنى ھاسىل قىلىدۇ
- `keyed_hash(key, data)`：ئاچقۇچ ئىشلىتىپ BLAKE3-MAC نى ھېسابلايدۇ
- `derive_key(context, key_material)`：دومەن ئايرىش كونتېكست قېتىچىسىغا ئاساسەن ئاچقۇچ ھاسىل قىلىدۇ
- `hash_uint64_block(m0, ..., m15, block_len)`：ئۇچۇر رېگىستىرلىرىغا سېلىنغان بىر بۆلەككە نۆل ئاجرىتىشلىق سىقىش ئېلىپ بېرىپ، كىچىك ئۇچ تەرتىپىدىكى تۇنجى 64 بىت پۈتۈن ساننى قايتۇرىدۇ

### بۆلەكلىك دەرەخ تارماقلىرى ۋە پاراللېل بىرلەشتۈرۈش

- `hash_with(data, on_block, block_size?)`：2 نىڭ دەرىجىسى بولغان بۆلەك چوڭلۇقى بويىچە ھەر بىر بۆلەك `(offset, block_len, sub_hash)` نى چىقىرىپ، ئاساسىي ھاشنى قايتۇرىدۇ
- `hash_blocks(data, block_size?)`：`(root_hash, block_hashes)` تۇپلىمىنى قايتۇرىدۇ
- `part_hash(offset, is_only, data, block_size?)`：`offset` بويىچە توغرىلانغان بىر بۆلەك مەلۇماتنىڭ تارماق ھاشىنى مۇستەقىل ھېسابلايدۇ (ئومۇمىي ئۇزۇنلۇق بىر بۆلەك ئۇزۇنلۇقىدىن ئاشمىسا، `is_only = true` دەپ بەلگىلەڭ)
- `merge_root(hashes)`：تەرتىپلىك ھەر بىر بۆلەك تارماق ھاشلىرىنى بىر قېتىمدا بىرلەشتۈرۈپ ئاساسىي خۇلاسانى ئەسلىگە كەلتۈرىدۇ
- `Merger`：`Merger()`、`push(sub_hash)`、`finalize()`、`reset()`、`count()`、`is_empty()`، تارماق ھاشلارنى ئېقىملىق قوشۇمچە بىرلەشتۈرىدۇ

### ئېقىملىق قوشۇمچە ھېسابلاش ۋە تۇراقلىقلار

- `Hasher(block_size?)`、`Hasher::keyed(key, block_size?)`、`Hasher::derive_key(context, block_size?)`、`Hasher::with_callback(on_block, block_size?)`：تۈرلۈك ئېقىملىق ھاش ماشىنىلىرىنى قۇراشتۇرىدۇ
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`：`BytesView` مەلۇماتىنى قوشۇمچە قوشۇش، خۇلاسا چىقىرىش ياكى ھالەتنى قايتا تەڭشەش
- `OUT_LEN`、`KEY_LEN`、`CHUNK_LEN`、`MIN_SIZE`：ئۆلچەملىك ئۇزۇنلۇق تۇراقلىقلىرى
- `Blake3Error`：`InvalidBlockSize`、`InvalidOffset`、`InvalidLength`، `message()` ئۇسۇلىنى تەمىنلەيدۇ

## ئىقتىدار باھالاش

${ ./bench.md }

باھالاش مەنبە كودى ۋە گرافىك سىزىش سكريپتى [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) دا كۆرسىتىلگەن.
