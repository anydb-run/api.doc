# color/bench

RGB/RGBA ଓ YUV420 ରଙ୍ଗ ସ୍ଥାନ ରୂପାନ୍ତରଣ ପ୍ରଦର୍ଶନ ବେଞ୍ଚମାର୍କ ସୁଟ୍, [color](https://github.com/anydb-run/api/tree/main/color) ର ଏନ୍‌କୋଡିଂ ଓ ଡିକୋଡିଂ ଥ୍ରୁପୁଟ୍ ମାପେ ଏବଂ `libwebp` C ନେଟିଭ୍ ରେଫରେନ୍ସ କାର୍ଯ୍ୟାନ୍ୱୟନ ସହ ତୁଳନା କରେ।

## ଚାଲାଇବା ପଦ୍ଧତି

Native କିମ୍ବା Wasm-GC ଅଧୀନରେ MoonBit ବେଞ୍ଚମାର୍କ ଚାଲାନ୍ତୁ:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` C ରେଫରେନ୍ସ ପ୍ରୋଗ୍ରାମ୍‌କୁ କମ୍ପାଇଲ୍ କରି ଚାଲାନ୍ତୁ ଏବଂ MoonBit ତୁଳନାତ୍ମକ ବେଞ୍ଚମାର୍କ ଚାଲାନ୍ତୁ:

```bash
bun ./color/bench/script/run.js
```

ତୁଳନାତ୍ମକ SVG ଚାର୍ଟ ପୂର୍ବଦର୍ଶନ କିମ୍ବା ସୃଷ୍ଟି କରନ୍ତୁ, ଏବଂ ପ୍ରଦର୍ଶନ ପ୍ରୋଫାଇଲିଂ ଚାଲାନ୍ତୁ:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## ମୂଲ୍ୟାୟନ ପ୍ରକଳ୍ପ

- `rgb_to_yuv_512`: ମଧ୍ୟମ ରିଜଲ୍ୟୁସନ୍ (512×384) RGB24 ରୁ YUV420 ପ୍ଲେନ୍ ଏନ୍‌କୋଡିଂ
- `rgba_to_yuv_1080p`: ଫୁଲ୍ HD (1920×1080) RGBA32 ରୁ YUV420 ପ୍ଲେନ୍ ଏନ୍‌କୋଡିଂ
- `yuv_to_rgb_512`: ମଧ୍ୟମ ରିଜଲ୍ୟୁସନ୍ (512×384) YUV420 ରୁ RGB24 ପୁନରୁଦ୍ଧାର
- `yuv_to_rgba_1080p`: ଫୁଲ୍ HD (1920×1080) YUV420 ରୁ RGBA32 ପୁନରୁଦ୍ଧାର
