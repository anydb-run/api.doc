# blake3/bench

BLAKE3 ক্রিপ্টোগ্রাফিক হ্যাশিং ও ব্লক-সাবট্রি মার্জিং পারফরম্যান্স বেঞ্চমার্ক স্যুট, যেটি ক্রস-টার্গেট থ্রুপুট পরিমাপ করে এবং অফিসিয়াল Rust `blake3` ও `b3_tree`-এর সঙ্গে তুলনামূলক মূল্যায়ন করে।

মূল লাইব্রেরিটি [blake3](https://github.com/anydb-run/api/tree/main/blake3)-এ অবস্থিত; সাধারণ বেঞ্চমার্ক টুল দেখুন [bench](https://github.com/anydb-run/api/tree/main/bench)।

## চালানোর পদ্ধতি

Native বা Wasm-GC-এর অধীনে release বেঞ্চমার্ক চালান করুন (JSON মেট্রিক আউটপুট হবে):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust নিয়ন্ত্রণ গ্রুপ এবং MoonBit ক্রস-টার্গেট সমন্বিত মূল্যায়ন চালান করুন:

```bash
bun ./blake3/bench/script/run.js
```

স্থানীয়ভাবে প্রিভিউ করুন বা তুলনামূলক SVG চার্ট তৈরি করুন, এছাড়া হটস্পট স্যাম্পলিং ও WAT বিশ্লেষণ চালান করুন:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## মূল্যায়নের বিষয়সমূহ

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: বিভিন্ন ইনপুট আকারে `@blake3.hash`-এর একক ডাইজেস্ট থ্রুপুট
- `hash_blocks_4m`: বড় পেলোডে `@blake3.hash_blocks` দ্বারা সব সাবব্লক হ্যাশ আউটপুট করতে সময় লাগে
- `merge_root`: `@blake3.merge_root` দ্বারা সাবব্লক ডাইজেস্ট অ্যারেতে Merkle ট্রি মার্জিং সম্পন্ন করতে সময় লাগে
