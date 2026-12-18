# color/bench

RGB/RGBA र YUV420 रङ-अवकाश रूपान्तरण प्रदर्शन बेन्चमार्क सुट, जुन [color](https://github.com/anydb-run/api/tree/main/color) को एन्कोडिङ र डिकोडिङ थ्रुपुट मापन गर्छ र `libwebp` को C नेटिभ सन्दर्भ कार्यान्वयनसँग तुलना गर्छ।

## सञ्चालन विधि

Native वा Wasm-GC मा MoonBit बेन्चमार्क सञ्चालन गर्नुहोस्:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` C सन्दर्भ प्रोग्राम कम्पाइल गरी सञ्चालन गर्नुहोस् र MoonBit तुलनात्मक बेन्चमार्क चलाउनुहोस्:

```bash
bun ./color/bench/script/run.js
```

तुलनात्मक SVG चार्ट पूर्वावलोकन वा उत्पन्न गर्नुहोस्, साथै प्रदर्शन प्रोफाइलिङ सञ्चालन गर्नुहोस्:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## मूल्याङ्कन परियोजनाहरू

- `rgb_to_yuv_512`: मध्यम रिजोल्युसन (512×384) को RGB24 लाई YUV420 प्लेनमा एन्कोड गर्ने
- `rgba_to_yuv_1080p`: फुल HD (1920×1080) को RGBA32 लाई YUV420 प्लेनमा एन्कोड गर्ने
- `yuv_to_rgb_512`: मध्यम रिजोल्युसन (512×384) को YUV420 लाई RGB24 मा पुनर्स्थापन गर्ने
- `yuv_to_rgba_1080p`: फुल HD (1920×1080) को YUV420 लाई RGBA32 मा पुनर्स्थापन गर्ने
