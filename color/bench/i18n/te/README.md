# color/bench

RGB/RGBA మరియు YUV420 కలర్ స్పేస్ మార్పిడి పనితీరు బెంచ్‌మార్క్ సెట్, [color](https://github.com/anydb-run/api/tree/main/color) ఎన్‌కోడింగ్ మరియు డీకోడింగ్ థ్రూపుట్‌ను కొలుస్తుంది, అలాగే `libwebp` C నేటివ్ రిఫరెన్స్ అమలుతో పోలుస్తుంది.

## నడపడం

Native లేదా Wasm-GC కింద MoonBit బెంచ్‌మార్క్‌ను నడపండి:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` C రిఫరెన్స్ ప్రోగ్రామ్‌ను కంపైల్ చేసి నడిపి, MoonBit పోలిక బెంచ్‌మార్క్‌ను నిర్వహించండి:

```bash
bun ./color/bench/script/run.js
```

పోలిక SVG చార్ట్‌ను ముందుగా చూడండి లేదా రూపొందించండి, అలాగే పనితీరు ప్రొఫైలింగ్‌ను నడపండి:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## మూల్యాంకన ప్రాజెక్టులు

- `rgb_to_yuv_512`: మధ్యస్థ రిజల్యూషన్ (512×384) RGB24 నుండి YUV420 ప్లేన్ ఎన్‌కోడింగ్
- `rgba_to_yuv_1080p`: ఫుల్ HD (1920×1080) RGBA32 నుండి YUV420 ప్లేన్ ఎన్‌కోడింగ్
- `yuv_to_rgb_512`: మధ్యస్థ రిజల్యూషన్ (512×384) YUV420 నుండి RGB24 పునరుద్ధరణ
- `yuv_to_rgba_1080p`: ఫుల్ HD (1920×1080) YUV420 నుండి RGBA32 పునరుద్ధరణ
