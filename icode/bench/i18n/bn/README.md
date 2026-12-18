# icode/bench

MoonBit সিরিয়ালাইজেশন বেনচমার্ক স্যুট — একই ডেটা সেটের আওতায় `icode`, `moonbitlang/protobuf` ও স্ট্যান্ডার্ড লাইব্রেরি `@json`-এর পারফরম্যান্স ও সাইজের তুলনা।

## টেস্ট ডেটা সেট

- `log`: ১০,০০০টি স্ট্রাকচার্ড অ্যাকসেস লগ
- `mesh`: ২৫,০০০টি 3D ট্রাইঅ্যাঙ্গুলার ভার্টিস মেশ
- `minecraft_savedata`: ৫০০টি গভীরভাবে নেস্টেড প্লেয়ার সেভ ডেটা
- `mk48`: ১,০০০টি রিয়েল-টাইম এন্টিটি ও টেরেইন আপডেট ফ্রেম

## মূল্যায়ন চালাও

Native ও Wasm-GC-এ আলাদাভাবে release বেনচমার্ক চালান:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

সম্পূর্ণ সিরিয়ালাইজ/ডিসিরিয়ালাইজ রাউন্ড-ট্রিপ যাচাই ও `@bench` স্মোক টেস্ট চালান:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## পারফরম্যান্স প্রোফাইলিং ও চার্ট জেনারেশন

Native Time Profiler-এর হটস্পট স্যাম্পল সংগ্রহ করুন (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC টেক্সট ইন্টারমিডিয়েট কোড (WAT) এক্সপোর্ট করে ইনলাইনিং ও বাউন্ডারি চেক বিশ্লেষণ করুন:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

স্থানীয়ভাবে প্রিভিউ নিন অথবা তিন লাইব্রেরির তুলনামূলক SVG চার্ট আপলোড করে মূল্যায়ন নথি হালনাগাদ করুন:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
