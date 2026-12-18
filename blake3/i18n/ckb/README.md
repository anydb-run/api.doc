# blake3

کتێبخانەی هەشکردنی کریپتۆگرافیکی BLAKE3 و پشتڕاستکردنەوەی دارچینە بلۆکییەکانی مێرکل، کە ڕووکار و ڕەفتاری لەگەڵ پێوەری Rust [b3_tree](https://github.com/u220/b3_tree) سازگارن.

پشتگیری لە هەشکردنی یەکجارە، پوختەی زیادکراوی ڕەوتی، دەرچوونی فراوانکراوی درێژایی‌نادیاری XOF، پشتڕاستکردنەوەی پەیام بە کلیل، بەرهەمهێنانی کلیل لە کۆنتێکست، بانگکردنەوەی هەشی ژێربلۆکی هەر بلۆکێک و یەکخستنی بلۆکی ڕەوتی (`Merger`) دەکات؛ لە ئامانجی Native پەرتەواکراوی C بۆ ARMv8 NEON و x86_64 AVX-512F+BW / AVX2 لە کاتی ڕەوانەکردن چالاک دەکات، لە ئامانجی Wasm پەستاندنی هاوتەریب SIMD128 چالاک دەکات، و لە ئامانجەکانی Wasm-GC و JS جێبەجێکردنی تۆمارە پێوەرییە بێ‌تەرخانکراوەکان بە کار دەهێنێت.

## نموونەی بەکارهێنان

لە `moon.pkg` دا هێنانەناوەوە:

```moonbit
import {
  "anydb/api/blake3",
}
```

هەژمارکردنی پوختەی ستاندارد، هەشی کلیل و یەکخستنی زیادکراو بەپێی بلۆک:

```moonbit
// هاشی یەکجارەیی ستاندارد و هاشی پارچە
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// پشتڕاستکردنەوەی کلیل و دەرهێنانی کلیلی کۆنتێکست
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// هەشی ژێربلۆکی هەر بلۆکێک بە شێوەی یەکجارە دەرچوێنێن، بۆ بەردەوامکردن لە خاڵی وەستاو و پشتڕاستکردنەوەی بلۆکی
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// هەشی ژێر بلۆکێکی تاکەی داتای شوێنی ئۆفست بە سەربەخۆ هەژمار بکە، پاشان بە ڕیز یەک بخەوە بۆ گەڕاندنەوەی هەشی ڕەگ
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

هەشکردنی زیادکراوی ڕەوتی، بانگکردنەوەی هەشی ژێربلۆکی هەر بلۆکێک و یەکخستنی ڕەوتیی ڕەگ:

```moonbit
// نووسینی ڕەوتیی ستاندارد و دەرچوونی فراوانکراو (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// بە شێوەی ڕەوت بنووسە و لە سنووری بلۆکەکاندا بانگکردنەوەی هەشی ژێربلۆک هەڵبژێرە
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// یەکخەری ڕەوتی بەکاربهێنە بۆ دانانی هەشی ژێربلۆکەکان بە ڕیز و گەڕاندنەوەی هەشی ڕەگ
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## ڕوونکردنەوەی ڕووکار

### پوختەی بنەڕەتی و دۆخەکانی کلیل

- `empty_hash()`：پوختەی ستانداردی BLAKE3 بۆ داهێنانی بەتاڵ دەگەڕێنێتەوە
- `hash(data)`：پوختەی ستانداردی `BytesView` هەژمار دەکات
- `hash_xof(data, out_len)`: پوختەی دەرچوونی فراوانکراو بە درێژی بایتی دیاریکراو دروست دەکات
- `keyed_hash(key, data)`：بە بەکارهێنانی کلیل BLAKE3-MAC هەژمار دەکات
- `derive_key(context, key_material)`：کلیلێک لەسەر بنەمای زنجیرەی کۆنتێکستی جیاکردنەوەی مەیدان بەرهەم دەهێنێت
- `hash_uint64_block(m0, ..., m15, block_len)`：بەبێ تەرخانکردن پەستاندنی بلۆکێکی تاک کە لە تۆمارەکانی پەیام جێگیر کراوە ئەنجام دەدات و 64 بیتە سەرەتاییەکەی بە ڕیزبەندی little-endian دەگەڕێنێتەوە

### دارچینە بلۆکییەکان و یەکخستنی هاوتەریب

- `hash_with(data, on_block, block_size?)`：بەپێی قەبارەی بلۆکی هێزی 2 دەگەڕێت، هەر `(offset, block_len, sub_hash)`ێک دەرچوێنێت و هەشی ڕەگ دەگەڕێنێتەوە
- `hash_blocks(data, block_size?)`：توێپێکەی `(root_hash, block_hashes)` دەگەڕێنێتەوە
- `part_hash(offset, is_only, data, block_size?)`：هەشی ژێر بلۆکێکی تاکەی داتای شوێنی هاوتەریب‌کراو بە `offset` بە سەربەخۆ هەژمار دەکات (کاتێک درێژایی گشتی لە قەبارەی بلۆک زیاتر نییە، `is_only = true` دابنێ)
- `merge_root(hashes)`：هەشی ژێربلۆکی ڕیزبەندی‌کراوی هەر بلۆکێک بە یەکجار یەک دەخاتەوە بۆ گەڕاندنەوەی پوختەی ڕەگ
- `Merger`：`Merger()`، `push(sub_hash)`، `finalize()`، `reset()`، `count()`، `is_empty()`، بۆ یەکخستنی زیادکراوی ڕەوتیی هەشی ژێربلۆک

### هەژمارکردنی زیادەیی ڕەوتی و نەگۆڕەکان

- `Hasher(block_size?)`، `Hasher::keyed(key, block_size?)`، `Hasher::derive_key(context, block_size?)`، `Hasher::with_callback(on_block, block_size?)`：جۆرە جیاوازەکانی هەشکەری ڕەوتی دروست دەکەن
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`：داتای `BytesView` بە شێوەی زیادکراو زیاد دەکەن، پوختە دەردەهێنن یان دۆخ ڕێک دەخەنەوە
- `OUT_LEN`، `KEY_LEN`، `CHUNK_LEN`، `MIN_SIZE`：نەگۆڕەکانی درێژایی ستاندارد
- `Blake3Error`：`InvalidBlockSize`، `InvalidOffset`، `InvalidLength`، ڕێگەی `message()` پێشکەش دەکات

## هەڵسەنگاندنی کارایی

${ ./bench.md }

کۆدی سەرچاوەی هەڵسەنگاندن و سکریپتی وێنەکێشان لە [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) دەدرێن.
