# color/bench

RGB/RGBA और YUV420 कलर स्पेस रूपांतरण प्रदर्शन बेंचमार्क सूट, जो [color](https://github.com/anydb-run/api/tree/main/color) की एन्कोडिंग और डिकोडिंग थ्रूपुट मापता है, और `libwebp` C नेटिव रेफरेंस इम्प्लीमेंटेशन से तुलना करता है।

## चलाने का तरीका

Native या Wasm-GC में MoonBit बेंचमार्क चलाएँ:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` C रेफरेंस प्रोग्राम को कंपाइल करके चलाएँ और MoonBit तुलनात्मक बेंचमार्क निष्पादित करें:

```bash
bun ./color/bench/script/run.js
```

तुलनात्मक SVG चार्ट का पूर्वावलोकन करें या जनरेट करें, और प्रदर्शन प्रोफाइलिंग चलाएँ:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## मूल्यांकन परियोजनाएँ

- `rgb_to_yuv_512`: मध्यम रिज़ॉल्यूशन (512×384) में RGB24 से YUV420 प्लेनर एन्कोडिंग
- `rgba_to_yuv_1080p`: फुल एचडी (1920×1080) में RGBA32 से YUV420 प्लेनर एन्कोडिंग
- `yuv_to_rgb_512`: मध्यम रिज़ॉल्यूशन (512×384) में YUV420 से RGB24 रिस्टोरेशन
- `yuv_to_rgba_1080p`: फुल एचडी (1920×1080) में YUV420 से RGBA32 रिस्टोरेशन
