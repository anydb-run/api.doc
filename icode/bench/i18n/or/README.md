# icode/bench

MoonBit ସରିଆଲାଇଜେସନ୍ ବେଞ୍ଚମାର୍କ ସୁଟ୍, ସମାନ ଡାଟାସେଟ୍ ସମୂହରେ `icode`, `moonbitlang/protobuf` ଓ ମାନକ ଲାଇବ୍ରେରୀ `@json` ର ପ୍ରଦର୍ଶନ ଓ ଆକାର ତୁଳନା କରେ।

## ପରୀକ୍ଷଣ ଡାଟାସେଟ୍

- `log`：10 ହଜାରଟି ଗଠିତ ଆକ୍ସେସ୍ ଲଗ୍
- `mesh`：25 ହଜାରଟି 3D ତ୍ରିକୋଣ ଶୀର୍ଷବିନ୍ଦୁ ମେସ୍
- `minecraft_savedata`：500ଟି ଗଭୀର ଭାବେ ନେଷ୍ଟଡ୍ ପ୍ଲେୟାର ସେଭ୍ ଡାଟା
- `mk48`：1 ହଜାରଟି ରିଅଲ୍-ଟାଇମ୍ ଏଣ୍ଟିଟି ଓ ଟେରେନ୍ ଅପଡେଟ୍ ଫ୍ରେମ୍

## ମୂଲ୍ୟାୟନ ଚାଲାଇବା

Native ଓ Wasm-GC ଉପରେ ଅଲଗା ଅଲଗା release ବେଞ୍ଚମାର୍କ ଚାଲାଇ：

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

ସମସ୍ତ ଏନ୍‌କୋଡିଂ-ଡିକୋଡିଂ ରାଉଣ୍ଡ-ଟ୍ରିପ୍ ଯାଞ୍ଚ ଓ `@bench` ସ୍ମୋକ୍ ଟେଷ୍ଟ ଚାଲାଇ：

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## ପ୍ରଦର୍ଶନ ପ୍ରୋଫାଇଲିଂ ଓ ଚାର୍ଟ ସୃଷ୍ଟି

Native Time Profiler ହଟ୍‌ସ୍ପଟ୍ ସ୍ୟାମ୍ପଲ୍ ସଂଗ୍ରହ（macOS `xctrace`）：

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC ଟେକ୍ସଟ୍ ଇଣ୍ଟରମିଡିଏଟ୍ କୋଡ୍（WAT）ଏକ୍ସପୋର୍ଟ କରି ଇନଲାଇନିଂ ଓ ବାଉଣ୍ଡ୍ସ ଚେକ୍ ବିଶ୍ଳେଷଣ：

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

ସ୍ଥାନୀୟ ଭାବେ ପ୍ରିଭ୍ୟୁ କରନ୍ତୁ କିମ୍ବା ତିନୋଟି ଲାଇବ୍ରେରୀ ତୁଳନା SVG ଚାର୍ଟ ଅପଲୋଡ୍ କରି ମୂଲ୍ୟାୟନ ଡକ୍ୟୁମେଣ୍ଟ ଅପଡେଟ୍ କରନ୍ତୁ：

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
