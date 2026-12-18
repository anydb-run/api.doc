# color/bench

RGB/RGBA ও YUV420 কালার স্পেস কনভার্সনের পারফরম্যান্স বেঞ্চমার্ক স্যুট, যা [color](https://github.com/anydb-run/api/tree/main/color)-এর এনকোডিং ও ডিকোডিং থ্রুপুট পরিমাপ করে এবং `libwebp` C নেটিভ রেফারেন্স ইমপ্লিমেন্টেশনের সাথে তুলনা করে।

## চালানোর পদ্ধতি

Native বা Wasm-GC-এ MoonBit বেঞ্চমার্ক চালানো:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` C রেফারেন্স প্রোগ্রাম কম্পাইল করে চালানো এবং MoonBit তুলনামূলক বেঞ্চমার্ক নির্বাহ করা:

```bash
bun ./color/bench/script/run.js
```

তুলনামূলক SVG চার্ট প্রিভিউ বা জেনারেট করা, এবং পারফরম্যান্স প্রোফাইলিং চালানো:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## মূল্যায়নের আইটেম

- `rgb_to_yuv_512`：মাঝারি রেজোলিউশন (512×384) RGB24 থেকে YUV420 প্লেনার এনকোডিং
- `rgba_to_yuv_1080p`：ফুল এইচডি (1920×1080) RGBA32 থেকে YUV420 প্লেনার এনকোডিং
- `yuv_to_rgb_512`：মাঝারি রেজোলিউশন (512×384) YUV420 থেকে RGB24-এ পুনরুদ্ধার
- `yuv_to_rgba_1080p`：ফুল এইচডি (1920×1080) YUV420 থেকে RGBA32-এ পুনরুদ্ধার
