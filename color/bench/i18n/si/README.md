# color/bench

RGB/RGBA සහ YUV420 වර්ණ අවකාශ පරිවර්තනය සඳහා කාර්යසාධන මිනුම් කට්ටලයක්, [color](https://github.com/anydb-run/api/tree/main/color) හි කේතන සහ විකේතන ප්‍රමාණාත්මකතාව මැන බලා `libwebp` C මුල් ආශ්‍රිත ඉදිරිපත් කිරීම සමඟ සංසන්දනය කරයි.

## ක්‍රියාත්මක කිරීමේ ක්‍රම

Native හෝ Wasm-GC යටතේ MoonBit මිනුම් ක්‍රියාත්මක කරන්න:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` C ආශ්‍රිත වැඩසටහන සංකේතනය කර ක්‍රියාත්මක කර, MoonBit සංසන්දන මිනුම් ක්‍රියාත්මක කරන්න:

```bash
bun ./color/bench/script/run.js
```

සංසන්දන SVG ප්‍රස්තාර පූර්වාපේක්ෂා හෝ ජනනය කර, කාර්යසාධන විශ්ලේෂණය ක්‍රියාත්මක කරන්න:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## ඇගයීමේ ව්‍යාපෘති

- `rgb_to_yuv_512`: මධ්‍යම විභේදනය (512×384) RGB24 සිට YUV420 තලීය කේතනයට පරිවර්තනය
- `rgba_to_yuv_1080p`: පූර්ණ HD (1920×1080) RGBA32 සිට YUV420 තලීය කේතනයට පරිවර්තනය
- `yuv_to_rgb_512`: මධ්‍යම විභේදනය (512×384) YUV420 සිට RGB24 වෙත ප්‍රතිස්ථාපනය
- `yuv_to_rgba_1080p`: පූර්ණ HD (1920×1080) YUV420 සිට RGBA32 වෙත ප්‍රතිස්ථාපනය
