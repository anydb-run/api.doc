# blake3

BLAKE3 ক্রিপ্টোগ্রাফিক হ্যাশিং এবং ব্লক-ভিত্তিক Merkle উপবৃক্ষ যাচাই লাইব্রেরি; ইন্টারফেস ও আচরণ Rust-এর [b3_tree](https://github.com/u220/b3_tree) স্পেসিফিকেশনের সঙ্গে

একবারে হ্যাশিং, স্ট্রিমিং ইনক্রিমেন্টাল ডাইজেস্ট, XOF-এর ইচ্ছামতো দৈর্ঘ্যের এক্সটেনশন আউটপুট, কী-ভিত্তিক মেসেজ অথেন্টিকেশন, কনটেক্সট থেকে কী ডেরাইভেশন, প্রতি ব্লকের উপ-হ্যাশ কলব্যাক এবং স্ট্রিমিং ব্লক মার্জিং (`Merger`) সমর্থন করে; Native টার্গেটে ARMv8 NEON এবং x86_64 AVX-512F+BW / AVX2 রানটাইম ডিস্ট্রিবিউশন C এক্সটেনশন সক্রিয় করে, Wasm টার্গেটে SIMD128 সমান্তরাল কম্প্রেশন সক্রিয় করে, Wasm-GC ও JS টার্গেটে শূন্য-অ্যালোকেশন স্কেলার রেজিস্টার বাস্তবায়ন চালায়।

## ব্যবহারের উদাহরণ

`moon.pkg`-এ অন্তর্ভুক্ত করুন:

```moonbit
import {
  "anydb/api/blake3",
}
```

মানক ডাইজেস্ট, কী-হ্যাশ এবং ব্লক অনুযায়ী ইনক্রিমেন্টাল মার্জিং গণনা করুন:

```moonbit
// মানক এককালীন হ্যাশিং এবং স্লাইস হ্যাশিং
let digest = @blake3.hash(data)
let slice_digest = @blake3.hash(data[:64])

// কী-ভিত্তিক অথেন্টিকেশন এবং কনটেক্সট কী ডেরাইভেশন
let mac = try! @blake3.keyed_hash(key_32b, data)
let sub_key = @blake3.derive_key("app/session/v1", secret)

// প্রতিটি ব্লকের উপ-হ্যাশ একবারে আউটপুট করুন, ব্রেকপয়েন্ট থেকে পুনরারম্ভ ও ব্লক-ভিত্তিক যাচাইয়ের জন্য
let (root, block_hashes) = try! @blake3.hash_blocks(data)

// অফসেটে অবস্থিত একক ডেটা ব্লকের উপ-হ্যাশ স্বতন্ত্রভাবে গণনা করুন, তারপর ক্রমবদ্ধভাবে মার্জ করে রুট হ্যাশ পুনরুদ্ধার করুন
let blk0 = try! @blake3.part_hash(0L, false, chunk0)
let blk1 = try! @blake3.part_hash(@blake3.MIN_SIZE.to_int64(), false, chunk1)
let merged = try! @blake3.merge_root([blk0, blk1])
let _ = (digest, slice_digest, mac, sub_key, root, block_hashes, merged)
```

স্ট্রিমিং ইনক্রিমেন্টাল হ্যাশিং, প্রতি ব্লকের উপ-হ্যাশ কলব্যাক এবং স্ট্রিমিং রুট মার্জিং:

```moonbit
// মানক স্ট্রিমিং রাইট এবং এক্সটেন্ডেড আউটপুট (XOF)
let hasher = try! @blake3.Hasher()
hasher.update(part_a)
hasher.update(part_b[:128])
let stream_digest = hasher.finalize()
let stream_xof = try! hasher.finalize_xof(64)

// স্ট্রিমিংভাবে লিখুন এবং ব্লকের সীমায় উপ-হ্যাশ কলব্যাক ট্রিগার করুন
let cb_hasher = try! @blake3.Hasher::with_callback((offset, len, sub_hash) => {
  ignore((offset, len, sub_hash))
})
cb_hasher.update(large_payload)
let cb_root = cb_hasher.finalize()

// স্ট্রিমিং মার্জার ব্যবহার করে ক্রম অনুযায়ী উপ-হ্যাশ প্রবেশ করিয়ে রুট হ্যাশ পুনরুদ্ধার করুন
let merger = @blake3.Merger()
try! merger.push(blk0)
try! merger.push(blk1)
let streamed_root = merger.finalize()
let _ = (stream_digest, stream_xof, cb_root, streamed_root)
```

## ইন্টারফেস বিবরণ

### মৌলিক ডাইজেস্ট ও কী মোড

- `empty_hash()`: শূন্য ইনপুটের অনুরূপ মানক BLAKE3 ডাইজেস্ট ফেরত দেয়
- `hash(data)`: `BytesView`-এর মানক ডাইজেস্ট গণনা করে
- `hash_xof(data, out_len)`: নির্দিষ্ট বাইট দৈর্ঘ্যের এক্সটেন্ডেবল আউটপুট ডাইজেস্ট তৈরি করে
- `keyed_hash(key, data)`: কী ব্যবহার করে BLAKE3-MAC গণনা করে
- `derive_key(context, key_material)`: ডোমেইন-সেপারেশন কনটেক্সট স্ট্রিং-এর ভিত্তিতে কী ডেরাইভ করে
- `hash_uint64_block(m0, ..., m15, block_len)`: মেসেজ রেজিস্টারে সংরক্ষিত একক ব্লকের ওপর শূন্য-অ্যালোকেশন কম্প্রেশন চালিয়ে লিটল-এন্ডিয়ান ক্রমে প্রথম 64-বিট পূর্ণসংখ্যা ফেরত দেয়

### ব্লক-ভিত্তিক উপবৃক্ষ ও সমান্তরাল মার্জিং

- `hash_with(data, on_block, block_size?)`: 2-এর ঘাত হিসেবে ব্লক আকার ধরে প্রতিটি ব্লকের `(offset, block_len, sub_hash)` আউটপুট করে এবং রুট হ্যাশ ফেরত দেয়
- `hash_blocks(data, block_size?)`: `(root_hash, block_hashes)` টুপল ফেরত দেয়
- `part_hash(offset, is_only, data, block_size?)`: `offset`-এর সঙ্গে অ্যালাইন করা অবস্থানে একক ব্লকের ডেটার উপ-হ্যাশ স্বতন্ত্রভাবে গণনা করে (মোট দৈর্ঘ্য এক ব্লকের সমান বা তার কম হলে `is_only = true` সেট করুন)
- `merge_root(hashes)`: ক্রমবদ্ধ প্রতিটি ব্লকের উপ-হ্যাশ একবারে মার্জ করে রুট ডাইজেস্ট পুনরুদ্ধার করে
- `Merger`: `Merger()`, `push(sub_hash)`, `finalize()`, `reset()`, `count()`, `is_empty()`—স্ট্রিমিংভাবে ইনক্রিমেন্টাল উপ-হ্যাশ মার্জ করে

### স্ট্রিমিং ইনক্রিমেন্টাল গণনা ও ধ্রুবক

- `Hasher(block_size?)`, `Hasher::keyed(key, block_size?)`, `Hasher::derive_key(context, block_size?)`, `Hasher::with_callback(on_block, block_size?)`: বিভিন্ন ধরনের স্ট্রিমিং হ্যাশার তৈরি করে
- `Hasher::update(data)` / `Hasher::finalize()` / `Hasher::finalize_xof(out_len)` / `Hasher::reset()` / `Hasher::count()` / `Hasher::is_empty()`: ইনক্রিমেন্টালভাবে `BytesView` ডেটা যোগ করে, ডাইজেস্ট নির্গত করে অথবা স্টেট রিসেট করে
- `OUT_LEN`, `KEY_LEN`, `CHUNK_LEN`, `MIN_SIZE`: মানক দৈর্ঘ্যের ধ্রুবক
- `Blake3Error`: `InvalidBlockSize`, `InvalidOffset`, `InvalidLength`; `message()` মেথড প্রদান করে

## কর্মদক্ষতা মূল্যায়ন

${ ./bench.md }

মূল্যায়নের সোর্স কোড ও চিত্র আঁকার স্ক্রিপ্টের জন্য [blake3/bench](https://github.com/anydb-run/api/tree/main/blake3/bench) দেখুন।
