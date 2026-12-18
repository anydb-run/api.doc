# buf/bench

ଉଚ୍ଚ-କାର୍ଯ୍ୟଦକ୍ଷତା ବାଇଟ୍ ବଫର୍ ଓ ଜିରୋ-କପି ସ୍କାନିଂ ବେଞ୍ଚମାର୍କ ସୁଟ୍, [buf](https://github.com/anydb-run/api/tree/main/buf)（`ByteBuf` ଓ `ReadBuf`）କୁ ମାନକ ଲାଇବ୍ରେରୀର `@buffer.Buffer`, `BytesView` ଏବଂ ସ୍କାଲାର୍ ପାର୍ସିଂ କାର୍ଯ୍ୟାନ୍ୱୟନ ସହ ତୁଳନା କରେ।

## ଚାଲାଇବା ପଦ୍ଧତି

Native କିମ୍ବା Wasm-GC ଅଧୀନରେ release ବେଞ୍ଚମାର୍କ ଚାଲାନ୍ତୁ:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

ବେଞ୍ଚମାର୍କ ସ୍କ୍ରିପ୍ଟ ମାଧ୍ୟମରେ ଚାଲାଇ ତୁଳନାତ୍ମକ ଚାର୍ଟ କିମ୍ବା ପ୍ରୋଫାଇଲିଂ ହଟ୍‌ସ୍ପଟ୍ ଆଉଟପୁଟ୍ କରନ୍ତୁ:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## ମୂଲ୍ୟାୟନ ପ୍ରକଳ୍ପ

- `push_u32_le_4k` / `push_u64_le_4k`: ଲିଟିଲ୍-ଏଣ୍ଡିଆନ୍ କ୍ରମରେ 32-ବିଟ୍ ଓ 64-ବିଟ୍ ଅନସାଇନ୍ ପୂର୍ଣ୍ଣାଙ୍କଗୁଡ଼ିକୁ ବ୍ୟାଚ୍‌ରେ ଲେଖନ୍ତୁ
- `push_bytes_64k` / `push_utf8_4k`: ବଡ଼ ବାଇଟ୍ ସ୍ଲାଇସ୍ ଯୋଡ଼ିବା ଏବଂ ASCII/UTF-8 ଷ୍ଟ୍ରିଙ୍ଗ୍ ଏନ୍‌କୋଡ୍ କରି ଲେଖିବା
- `frame_mux_4k`: ଲମ୍ବ ପୁନଃଭରଣ（`patch_uint32_le`）ସହିତ ବହୁ-ଫ୍ରେମ୍ ବାଇନାରି ପ୍ୟାକେଟ୍ ମଲ୍ଟିପ୍ଲେକ୍ସରେ ଲେଖିବା
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf`ରେ ଏକକ ବାଇଟ୍（`\n`）ଏବଂ ଲାଇନ୍ ବ୍ରେକ୍（`\r\n`）ର ଦ୍ରୁତ ସ୍କାନିଂ
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` ଦ୍ୱାରା ASCII ଦଶମିକ ପୂର୍ଣ୍ଣାଙ୍କଗୁଡ଼ିକୁ ବ୍ୟାଚ୍‌ରେ ପାର୍ସ କରିବା
