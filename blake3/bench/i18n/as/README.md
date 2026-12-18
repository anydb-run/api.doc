# blake3/bench

BLAKE3 ক্ৰিপ্টোগ্ৰাফিক হেছ আৰু ব্লক-উপবৃক্ষ একত্ৰীকৰণ কাৰ্যক্ষমতা মানদণ্ড সংগ্ৰহ, লক্ষ্য-পৰ্ক্ৰীয়া থ্ৰুপুট পৰিমাপ কৰি আনুষ্ঠানিক Rust `blake3` আৰু `b3_tree`-ৰ সৈতে তুলনামূলক মূল্যায়ন কৰা হয়।

মূল লাইব্ৰেৰীটি [blake3](https://github.com/anydb-run/api/tree/main/blake3)-ত আছে, সাধাৰণ মানদণ্ড সঁজুলিটি [bench](https://github.com/anydb-run/api/tree/main/bench)-ত চাওক।

## চলোৱাৰ পদ্ধতি

Native বা Wasm-GC-ত release মানদণ্ড চলাওক (JSON সূচক আউটপুট হয়):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust নিয়ন্ত্ৰণ গোট আৰু MoonBit-ৰ লক্ষ্য-অন্তৰ্ভুক্ত সামগ্ৰিক মূল্যায়ন চলাওক:

```bash
bun ./blake3/bench/script/run.js
```

স্থানীয়ভাৱে পূৰ্বদৰ্শন কৰক বা তুলনামূলক SVG চাৰ্ট তৈয়াৰ কৰক, লগতে হট-ছ্পট নমুনা সংগ্ৰহ আৰু WAT বিশ্লেষণ চলাওক:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## মূল্যায়ন প্ৰকল্প

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: বিভিন্ন ইনপুট আকাৰত `@blake3.hash`-ৰ একক সাৰাংশ থ্ৰুপুট
- `hash_blocks_4m`: ডাঙৰ লোডত `@blake3.hash_blocks`-এ সকলো উপব্লক হেছ আউটপুট কৰিবলৈ লোৱা সময়
- `merge_root`: উপব্লক সাৰাংশৰ এৰেৰ ওপৰত `@blake3.merge_root`-এ Merkle বৃক্ষ একত্ৰীকৰণ সম্পন্ন কৰিবলৈ লোৱা সময়
