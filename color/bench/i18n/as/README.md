# color/bench

RGB/RGBA আৰু YUV420 ৰং-স্থান ৰূপান্তৰৰ কাৰ্যক্ষমতা মানদণ্ড সংকলন, যিয়ে [color](https://github.com/anydb-run/api/tree/main/color)-ৰ এনকোডিং আৰু ডিকোডিং থ্ৰুপুট জুখি `libwebp`-ৰ C নেটিভ তুলনামূলক কাৰ্যান্বয়নৰ সৈতে তুলনা কৰে।

## চলোৱাৰ পদ্ধতি

Native বা Wasm-GC-ত MoonBit মানদণ্ড চলাওক:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp`-ৰ C তুলনামূলক প্ৰগ্ৰামটো কম্পাইল কৰি চলাওক আৰু MoonBit তুলনামূলক মানদণ্ডটো কাৰ্যকৰী কৰাওক:

```bash
bun ./color/bench/script/run.js
```

তুলনামূলক SVG চাৰ্ট পূৰ্বদৰ্শন কৰাওক বা সৃষ্টি কৰাওক, লগতে কাৰ্যক্ষমতা বিশ্লেষণো চলাওক:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## মূল্যায়নৰ বিষয়সমূহ

- `rgb_to_yuv_512`: মধ্যমীয়া ৰিজ'লিউচনৰ (512×384) RGB24-ৰ পৰা YUV420 প্লেনাৰ এনকোডিং
- `rgba_to_yuv_1080p`: ফুল HD (1920×1080) RGBA32-ৰ পৰা YUV420 প্লেনাৰ এনকোডিং
- `yuv_to_rgb_512`: মধ্যমীয়া ৰিজ'লিউচনৰ (512×384) YUV420-ৰ পৰা RGB24-লৈ পুনৰুদ্ধাৰ
- `yuv_to_rgba_1080p`: ফুল HD (1920×1080) YUV420-ৰ পৰা RGBA32-লৈ পুনৰুদ্ধাৰ
