# ihash/bench

ଅ-କ୍ରିପ୍ଟୋଗ୍ରାଫିକ୍ ଉଚ୍ଚ-ଗତି ହ୍ୟାଶ୍ ଓ କୀ-ଷ୍ଟ୍ରିମ୍ ଜେନେରେସନ୍ ବେଞ୍ଚମାର୍କ ସୁଟ୍; [ihash](https://github.com/anydb-run/api/tree/main/ihash) କୁ MoonBit ମାନକ ଲାଇବ୍ରେରିର `Hasher` ଏବଂ Rust ରେଫରେନ୍ସ କାର୍ଯ୍ୟାନ୍ୱୟନ ସହ ଥ୍ରୁପୁଟ୍ ଦୃଷ୍ଟିରୁ ତୁଳନା କରେ।

## ଚାଲାଇବା ପଦ୍ଧତି

Native କିମ୍ବା Wasm-GC ଅଧୀନରେ release ବେଞ୍ଚମାର୍କ ଚାଲାନ୍ତୁ:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rust ନିୟନ୍ତ୍ରଣ ଗ୍ରୁପ୍ ଏବଂ MoonBit କ୍ରସ୍-ଟାର୍ଗେଟ୍ ସମନ୍ୱିତ ମୂଲ୍ୟାୟନ ଚାଲାନ୍ତୁ:

```bash
bun ./ihash/bench/script/run.js
```

ତୁଳନାତ୍ମକ SVG ଚାର୍ଟ ପୂର୍ବଦର୍ଶନ କିମ୍ବା ଜେନେରେଟ୍ କରନ୍ତୁ, ଏବଂ ପରଫର୍ମାନ୍ସ ପ୍ରୋଫାଇଲିଂ ଚାଲାନ୍ତୁ:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## ମୂଲ୍ୟାୟନ ପ୍ରକଳ୍ପ

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: ବିଭିନ୍ନ ଇନ୍‌ପୁଟ୍ ବାଇଟ୍ ଲମ୍ବରେ `@ihash.hash64` ଏବଂ ମାନକ ଲାଇବ୍ରେରିର `Hasher` ମଧ୍ୟରେ ଡାଇଜେଷ୍ଟ ଥ୍ରୁପୁଟ୍ ତୁଳନା
- `stream_1m`: `@ihash.Stream::fill` ଦ୍ୱାରା ଲଗାତାର 1 MiB ସ୍ୟୁଡୋ-ର୍ୟାଣ୍ଡମ୍ କୀ-ଷ୍ଟ୍ରିମ୍ ଜେନେରେଟ୍ କରିବାର ଥ୍ରୁପୁଟ୍
