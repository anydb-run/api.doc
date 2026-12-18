# color/bench

RGB/RGBA ಮತ್ತು YUV420 ವರ್ಣಪ್ರದೇಶ ರೂಪಾಂತರ ಕಾರ್ಯಕ್ಷಮತೆ ಮಾನದಂಡ ಸಂಗ್ರಹ; [color](https://github.com/anydb-run/api/tree/main/color) ನ ಎನ್‌ಕೋಡಿಂಗ್ ಮತ್ತು ಡಿಕೋಡಿಂಗ್ ಥ್ರೂಪುಟ್ ಅನ್ನು ಅಳೆಯುವುದು ಹಾಗೂ `libwebp` C ನೇಟಿವ್ ಉಲ್ಲೇಖ ಅನುಷ್ಠಾನದೊಂದಿಗೆ ಹೋಲಿಕೆ

## ನಡೆಸುವ ವಿಧಾನ

Native ಅಥವಾ Wasm-GC ಅಡಿಯಲ್ಲಿ MoonBit ಮಾನದಂಡವನ್ನು ನಡೆಸಿ:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` C ಉಲ್ಲೇಖ ಪ್ರೋಗ್ರಾಂ ಅನ್ನು ಕಂಪೈಲ್ ಮಾಡಿ ನಡೆಸಿ, ನಂತರ MoonBit ಹೋಲಿಕೆ ಮಾನದಂಡವನ್ನು ಕಾರ್ಯಗತಗೊಳಿಸಿ:

```bash
bun ./color/bench/script/run.js
```

ಹೋಲಿಕೆ SVG ಚಾರ್ಟ್‌ಗಳನ್ನು ಪೂರ್ವದರ್ಶನ ಮಾಡಿ ಅಥವಾ ರಚಿಸಿ, ಹಾಗೂ ಕಾರ್ಯಕ್ಷಮತಾ ವಿಶ್ಲೇಷಣೆಯನ್ನು ನಡೆಸಿ:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## ಮೌಲ್ಯಮಾಪನ ಐಟಂಗಳು

- `rgb_to_yuv_512`: ಮಧ್ಯಮ ರೆಸಲ್ಯೂಷನ್ (512×384) RGB24 ಅನ್ನು YUV420 ಪ್ಲೇನ್ ಎನ್‌ಕೋಡಿಂಗ್‌ಗೆ ಪರಿವರ್ತಿಸುವುದು
- `rgba_to_yuv_1080p`: ಪೂರ್ಣ HD (1920×1080) RGBA32 ಅನ್ನು YUV420 ಪ್ಲೇನ್ ಎನ್‌ಕೋಡಿಂಗ್‌ಗೆ ಪರಿವರ್ತಿಸುವುದು
- `yuv_to_rgb_512`: ಮಧ್ಯಮ ರೆಸಲ್ಯೂಷನ್ (512×384) YUV420 ಅನ್ನು RGB24 ಆಗಿ ಮರುಪರಿವರ್ತಿಸುವುದು
- `yuv_to_rgba_1080p`: ಪೂರ್ಣ HD (1920×1080) YUV420 ಅನ್ನು RGBA32 ಆಗಿ ಮರುಪರಿವರ್ತಿಸುವುದು
