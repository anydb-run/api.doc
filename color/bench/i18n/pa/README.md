# color/bench

RGB/RGBA ਅਤੇ YUV420 ਰੰਗ-ਸਪੇਸ ਰੂਪਾਂਤਰਣ ਪ੍ਰਦਰਸ਼ਨ ਬੈਂਚਮਾਰਕ ਸੂਟ, ਜੋ [color](https://github.com/anydb-run/api/tree/main/color) ਦੀ ਐਨਕੋਡਿੰਗ ਅਤੇ ਡੀਕੋਡਿੰਗ ਥਰੋਪੁੱਟ ਨੂੰ ਮਾਪਦਾ ਹੈ ਅਤੇ `libwebp` C ਨੇਟਿਵ ਰੈਫਰੈਂਸ ਇਮਪਲੀਮੈਂਟੇਸ਼ਨ ਨਾਲ ਤੁਲਨਾ ਕਰਦਾ ਹੈ।

## ਚਲਾਉਣ ਦਾ ਤਰੀਕਾ

Native ਜਾਂ Wasm-GC ਹੇਠ MoonBit ਬੈਂਚਮਾਰਕ ਚਲਾਓ:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` C ਰੈਫਰੈਂਸ ਪ੍ਰੋਗਰਾਮ ਨੂੰ ਕੰਪਾਈਲ ਕਰਕੇ ਚਲਾਓ ਅਤੇ MoonBit ਤੁਲਨਾਤਮਕ ਬੈਂਚਮਾਰਕ ਨਿਭਾਓ:

```bash
bun ./color/bench/script/run.js
```

ਤੁਲਨਾਤਮਕ SVG ਚਾਰਟ ਦਾ ਪੂਰਵ-ਅਵਲੋਕਨ ਕਰੋ ਜਾਂ ਉਸਨੂੰ ਜਨਰੇਟ ਕਰੋ, ਅਤੇ ਪ੍ਰਦਰਸ਼ਨ ਪ੍ਰੋਫਾਈਲਿੰਗ ਚਲਾਓ:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## ਮੁਲਾਂਕਣ ਪ੍ਰੋਜੈਕਟ

- `rgb_to_yuv_512`：ਮੱਧਮ ਰੈਜ਼ੋਲਿਊਸ਼ਨ (512×384) RGB24 ਤੋਂ YUV420 ਪਲੇਨ ਐਨਕੋਡਿੰਗ
- `rgba_to_yuv_1080p`：ਫੁੱਲ HD (1920×1080) RGBA32 ਤੋਂ YUV420 ਪਲੇਨ ਐਨਕੋਡਿੰਗ
- `yuv_to_rgb_512`：ਮੱਧਮ ਰੈਜ਼ੋਲਿਊਸ਼ਨ (512×384) YUV420 ਤੋਂ RGB24 ਵਿੱਚ ਮੁੜ-ਬਣਾਉਣਾ
- `yuv_to_rgba_1080p`：ਫੁੱਲ HD (1920×1080) YUV420 ਤੋਂ RGBA32 ਵਿੱਚ ਮੁੜ-ਬਣਾਉਣਾ
