# icode/bench

MoonBit সেৰিয়েলাইজেচন বেঞ্চমাৰ্ক টেষ্ট সুটে একেই ডেটাছেটৰ সমষ্টিত `icode`, `moonbitlang/protobuf` আৰু মানক লাইব্ৰেৰী `@json`-ৰ কাৰ্যক্ষমতা আৰু আকাৰৰ তুলনা কৰে।

## টেষ্ট ডেটাছেট

- `log`: ১০,০০০ টা গঠিত অ্যাক্সেছ লগ
- `mesh`: ২৫,০০০ টা 3D ত্ৰিভুজীয় শীৰ্ষবিন্দু মেছ
- `minecraft_savedata`: ৫০০ টা গভীৰভাৱে নেষ্ট কৰা খেলুৱৈৰ ছেভ ফাইল
- `mk48`: ১,০০০ টা ৰিয়েল-টাইম এণ্টিটি আৰু ভূ-আকৃতি আপডেট ফ্ৰেম

## বেঞ্চমাৰ্ক চলাবলৈ

Native আৰু Wasm-GC-ত পৃথক পৃথকভাৱে release বেঞ্চমাৰ্ক চলাওক:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

সকলো এনকোড-ডিকোড ৰাউণ্ড-ট্ৰিপ প্ৰমাণীকৰণ আৰু `@bench` স্মোক টেষ্ট চলাওক:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## কাৰ্যক্ষমতা প্ৰফাইলিং আৰু চাৰ্ট উৎপাদন

Native Time Profiler-ৰ হটছপট নমুনা সংগ্ৰহ কৰক (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC টেক্সট ইণ্টাৰমিডিয়েট কোড (WAT) এক্সপ'ৰ্ট কৰি ইনলাইনিং আৰু বাউণ্ডাৰি চেক বিশ্লেষণ কৰক:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

স্থানীয়ভাৱে পূৰ্বদৰ্শন কৰক অথবা তিনিটা লাইব্ৰেৰীৰ তুলনা SVG চাৰ্ট আপল'ড কৰি মূল্যায়ন নথি আপডেট কৰক:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
