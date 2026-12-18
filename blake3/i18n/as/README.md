# blake3

BLAKE3 ক্ৰিপ্টোগ্ৰাফিক হেছ আৰু ব্লক-ভিত্তিক Merkle উপবৃক্ষ যাচাই লাইব্ৰেৰী; ইয়াৰ ইণ্টাৰফেচ আৰু আচৰণ Rust-ৰ [b3_tree](https://github.com/u220/b3_tree) স্পেচিফিকেচনৰ সৈতে সামঞ্জস্যপূৰ্ণ।

একবাৰীয়া হেছিং, ষ্ট্ৰীমিং ইনক্ৰিমেণ্টেল ডাইজেষ্ট, XOF ইচ্ছানুসৰি দৈৰ্ঘ্যৰ এক্সটেণ্ডেড আউটপুট, কী-ভিত্তিক সন্দেশ প্ৰমাণীকৰণ, কন্টেক্স্ট-কী ডেৰিভেচন, প্ৰতিটো ব্লকৰ উপ-হেছ কলবেক আৰু ষ্ট্ৰীমিং ব্লক মৰ্জিং (`Merger`) সমৰ্থন কৰে। Native টাৰ্গেটত ARMv8 NEON আৰু x86_64 AVX-512F+BW / AVX2 ৰানটাইম ডিষ্ট্ৰিবিউচন C এক্সটেণশ্বন সক্ৰিয় কৰে, Wasm টাৰ্গেটত SIMD128 সমান্তৰাল কম্প্ৰেছন সক্ৰিয় কৰে, আৰু Wasm-GC আৰু JS টাৰ্গেটত শূন্য-এলোকেচন স্কেলাৰ ৰেজিষ্টাৰ কাৰ্যান্বয়ন চলায়।

## ব্যৱহাৰৰ উদাহৰণ

`moon.pkg`-ত লগ কৰক:

```moonbit
import {
  "anydb/api/blake3",
}
```

মানক ডাইজেষ্ট, কী-হেছ আৰু ব্লক অনুসৰি ইনক্ৰিমেণ্টেল মৰ্জিং গণনা কৰা:

```moonbit
// মানক এককালীন হেছ আৰু স্লাইচ হেছ
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// কী প্ৰমাণন আৰু পৰিৱেশ-ভিত্তিক কী উৎপত্তি
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// একবাৰে প্ৰতিটো ব্লকৰ উপ-হেছ আউটপুট কৰে, ব্ৰেকপইণ্টৰ পৰা পুনৰ আৰম্ভ কৰা আৰু ব্লক-ভিত্তিক যাচাইৰ বাবে ব্যৱহাৰ কৰা হয়
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// অফছেটত থকা এটা ডেটা ব্লকৰ উপ-হেছ স্বতন্ত্ৰভাৱে গণনা কৰি, ক্ৰমবদ্ধভাৱে মৰ্জ কৰি ৰুট হেছ পুনৰুদ্ধাৰ কৰা হয়
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

ষ্ট্ৰীমিং ইনক্ৰিমেণ্টেল হেছিং, প্ৰতিটো ব্লকৰ উপ-হেছ কলবেক আৰু ষ্ট্ৰীমিং ৰুট মৰ্জিং:

```moonbit
// মানক ষ্ট্ৰীম লেখা আৰু সম্প্ৰসাৰিত আউটপুট (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// ষ্ট্ৰীমিংভাৱে লিখি ব্লক-সীমাৰ অৱস্থাত উপ-হেছ কলবেক সক্ৰিয় কৰে
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// ষ্ট্ৰীমিং মৰ্জাৰ ব্যৱহাৰ কৰি ক্ৰমানুসৰি উপ-হেছ পুশ কৰি ৰুট হেছ পুনৰুদ্ধাৰ কৰে
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## ইণ্টাৰফেচৰ বিৱৰণ

### মৌলিক সাৰাংশ আৰু কী মোড

- `empty_hash()`: খালী ইনপুটৰ অনুৰূপ মানক BLAKE3 ডাইজেষ্ট ঘূৰাই দিয়ে
- `hash(data)`: `BytesView`-ৰ মানক ডাইজেষ্ট গণনা কৰে
- `hash_xof(data, out_len)`: নিৰ্ধাৰিত বাইট দৈৰ্ঘ্যৰ প্ৰসাৰণযোগ্য আউটপুট ডাইজেষ্ট উৎপন্ন কৰা
- `keyed_hash(key, data)`: কী ব্যৱহাৰ কৰি BLAKE3-MAC গণনা কৰে
- `derive_key(context, key_material)`: ডোমেইন-সেপাৰেচন কন্টেক্স্ট ষ্ট্ৰিংৰ ভিত্তিত কী ডেৰ
- `hash_uint64_block(m0, ..., m15, block_len)`：মেছাজ ৰেজিষ্টাৰত সুমোৱা একক ব্লকৰ ওপৰত শূন্য-বণ্টন সংকোচন চলাই লিটল-এণ্ডিয়ান ক্ৰমৰ প্ৰথম 64 বিটৰ পূৰ্ণসংখ্যা ঘূৰাই দিয়ে

### ব্লক-অৱ-বৃক্ষ আৰু সমান্তৰাল একত্ৰীকৰণ

- `hash_with(data, on_block, block_size?)`：2-ৰ ঘাত ব্লক-আকাৰেৰে পৰ্যবেক্ষণ কৰি প্ৰতিটো ব্লকৰ `(offset, block_len, sub_hash)` আউটপুট কৰি ৰুট হেছ ঘূৰাই দিয়ে
- `hash_blocks(data, block_size?)`：`(root_hash, block_hashes)` টুপল ঘূৰাই দিয়ে
- `part_hash(offset, is_only, data, block_size?)`：`offset`-ৰ সংৰেখিত অৱস্থানত একক ব্লক ডেটাৰ উপ-হেছ স্বতন্ত্ৰভাৱে গণনা কৰে (মুঠ দৈৰ্ঘ্য এক ব্লকৰ সমান বা কম হ'লে `is_only = true` ৰাখিব)
- `merge_root(hashes)`：ক্ৰমবদ্ধ প্ৰতিটো ব্লকৰ উপ-হেছ একেবাৰে একত্ৰিত কৰি ৰুট সাৰাংশ পুনৰুদ্ধাৰ কৰে
- `Merger`：`Merger()`、`push(sub_hash)`、`finalize()`、`reset()`、`count()`、`is_empty()`—প্ৰবাহমুখী ক্ৰমাগত উপ-হেছ একত্ৰীকৰণ

### প্ৰৱাহমূলক বৰ্দ্ধিত গণনা আৰু ধ্ৰুৱক

- `Hasher(block_size?)`、`Hasher::keyed(key, block_size?)`、`Hasher::derive_key(context, block_size?)`、`Hasher::with_callback(on_block, block_size?)`：বিভিন্ন ধৰণৰ প্ৰবাহমুখী হেছাৰ নিৰ্মাণ কৰে
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`：`BytesView` ডেটা ক্ৰমাগতভাৱে যোগ কৰে, সাৰাংশ নিষ্কাশন কৰে অথবা অৱস্থা পুনৰাৰম্ভ কৰে
- `OUT_LEN`、`KEY_LEN`、`CHUNK_LEN`、`MIN_SIZE`：মানক দৈৰ্ঘ্য ধ্ৰুৱকসমূহ
- `Blake3Error`：`InvalidBlockSize`、`InvalidOffset`、`InvalidLength`—`message()` পদ্ধতি প্ৰদান কৰে

## প্ৰদৰ্শন পৰীক্ষা

${ ./bench.md }

মূল্যায়নৰ স'ৰ্সক'ড আৰু চিত্ৰ অংকন স্ক্ৰিপ্ট [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench)-ত চাওক।
