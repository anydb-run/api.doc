# color/bench

RGB/RGBA आणि YUV420 रंग अवकाश रूपांतरणाची कार्यक्षमता मापन संच, [color](https://github.com/anydb-run/api/tree/main/color) च्या एन्कोडिंग आणि डिकोडिंग थ्रूपुटचे मापन करतो तसेच `libwebp` C नेटिव्ह संदर्भ अंमलबजावणीशी तुलना करतो.

## चालवण्याची पद्धत

Native किंवा Wasm-GC अंतर्गत MoonBit मापन चालवा:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` C संदर्भ प्रोग्राम कंपाइल करून चालवा आणि MoonBit तुलनात्मक मापन प्रयोग करा:

```bash
bun ./color/bench/script/run.js
```

तुलनात्मक SVG आलेख पूर्वावलोकन करा किंवा तयार करा, तसेच कार्यक्षमता विश्लेषण चालवा:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## मूल्यमापन प्रकल्प

- `rgb_to_yuv_512`: मध्यम रिझोल्यूशन (512×384) RGB24 पासून YUV420 प्लेन एन्कोडिंग
- `rgba_to_yuv_1080p`: फुल HD (1920×1080) RGBA32 पासून YUV420 प्लेन एन्कोडिंग
- `yuv_to_rgb_512`: मध्यम रिझोल्यूशन (512×384) YUV420 पासून RGB24 पुनर्स्थापन
- `yuv_to_rgba_1080p`: फुल HD (1920×1080) YUV420 पासून RGBA32 पुनर्स्थापन
