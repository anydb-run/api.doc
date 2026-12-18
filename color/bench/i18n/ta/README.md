# color/bench

RGB/RGBA மற்றும் YUV420 நிறவெளி மாற்றச் செயல்திறன் அளவீட்டுத் தொகுப்பு; [color](https://github.com/anydb-run/api/tree/main/color)-இன் குறியாக்கம் மற்றும் விலக்குதல் வீச்சை அளவிட்டு, `libwebp` C அசல் குறிப்புச் செயலாக்கத்துடன் ஒப்பிடுகிறது.

## இயக்கும் முறை

Native அல்லது Wasm-GC கீழ் MoonBit அளவீட்டை இயக்கவும்:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` C குறிப்பு நிரலைத் தொகுத்து இயக்கி, MoonBit ஒப்பீட்டு அளவீட்டை நடத்தவும்:

```bash
bun ./color/bench/script/run.js
```

ஒப்பீட்டு SVG வரைபடத்தை முன்னோட்டமாகப் பார்க்கவும் அல்லது உருவாக்கவும்; மேலும் செயல்திறன் பகுப்பாய்வையும் இயக்கவும்:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## மதிப்பீட்டுப் பிரிவுகள்

- `rgb_to_yuv_512`: நடுத்தர தீர்மானம் (512×384) RGB24-ஐ YUV420 தளக் குறியாக்கமாக மாற்றுதல்
- `rgba_to_yuv_1080p`: முழு HD (1920×1080) RGBA32-ஐ YUV420 தளக் குறியாக்கமாக மாற்றுதல்
- `yuv_to_rgb_512`: நடுத்தர தீர்மானம் (512×384) YUV420-ஐ RGB24-ஆக மீட்டமைத்தல்
- `yuv_to_rgba_1080p`: முழு HD (1920×1080) YUV420-ஐ RGBA32-ஆக மீட்டமைத்தல்
