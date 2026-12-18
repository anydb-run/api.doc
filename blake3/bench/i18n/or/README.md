# blake3/bench

BLAKE3 କ୍ରିପ୍ଟୋଗ୍ରାଫିକ୍ ହ୍ୟାଶ୍ ଓ ବ୍ଲକ୍-ସବ୍‌ଟ୍ରି ମର୍ଜ୍ ପ୍ରଦର୍ଶନ ବେଞ୍ଚମାର୍କ୍ ସୁଟ୍; ବିଭିନ୍ନ ଲକ୍ଷ୍ୟରେ ଥ୍ରୁପୁଟ୍ ମାପି ଅଫିସିଆଲ୍ Rust `blake3` ଓ `b3_tree` ସହ ତୁଳନାତ୍ମକ ମୂଲ୍ୟାୟନ କରେ।

ମୁଖ୍ୟ ଲାଇବ୍ରେରି [blake3](https://github.com/anydb-run/api/tree/main/blake3)ରେ ଥିବାବେଳେ, ସାଧାରଣ ବେଞ୍ଚମାର୍କ୍ ଟୁଲ୍ [bench](https://github.com/anydb-run/api/tree/main/bench)ରେ ଉପଲବ୍ଧ।

## ଚାଲାଇବା ପଦ୍ଧତି

Native କିମ୍ବା Wasm-GCରେ release ବେଞ୍ଚମାର୍କ୍ ଚାଲାଇ (JSON ସୂଚକାଙ୍କ ଆଉଟପୁଟ୍ କରି):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust ନିୟନ୍ତ୍ରଣ ଗ୍ରୁପ୍ ଓ MoonBitର କ୍ରସ୍-ଟାର୍ଗେଟ୍ ସମନ୍ୱିତ ମୂଲ୍ୟାୟନ ଚାଲାନ୍ତୁ:

```bash
bun ./blake3/bench/script/run.js
```

ସ୍ଥାନୀୟ ଭାବେ ପୂର୍ବଦର୍ଶନ କରନ୍ତୁ କିମ୍ବା ତୁଳନାତ୍ମକ SVG ଚାର୍ଟ ଜେନେରେଟ୍ କରନ୍ତୁ, ଏବଂ ହଟ୍‌ସ୍ପଟ୍ ସ୍ୟାମ୍ପଲିଂ ଓ WAT ବିଶ୍ଳେଷଣ ଚାଲାନ୍ତୁ:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## ମୂଲ୍ୟାୟନ ପ୍ରକଳ୍ପ

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: ବିଭିନ୍ନ ଇନ୍‌ପୁଟ୍ ଆକାରରେ `@blake3.hash`ର ଏକକ ସାରାଂଶ ଥ୍ରୁପୁଟ୍
- `hash_blocks_4m`: ବଡ଼ ପୋର୍ଟ ଲୋଡ୍‌ରେ `@blake3.hash_blocks` ସମସ୍ତ ସବ୍‌ବ୍ଲକ୍ ହ୍ୟାଶ୍ ଆଉଟପୁଟ୍ କରିବାକୁ ନେଉଥିବା ସମୟ
- `merge_root`: ସବ୍‌ବ୍ଲକ୍ ସାରାଂଶ ଆରେକୁ Merkle ଟ୍ରି ମର୍ଜ୍ କରିବା ପାଇଁ `@blake3.merge_root`କୁ ନେଉଥିବା ସମୟ
