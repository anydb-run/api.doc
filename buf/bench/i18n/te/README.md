# buf/bench

అధిక-పనితీరు బైట్ బఫర్ మరియు జీరో-కాపీ స్కానింగ్ బెంచ్‌మార్క్ సూట్, [buf](https://github.com/anydb-run/api/tree/main/buf)（`ByteBuf` మరియు `ReadBuf`）ను ప్రామాణిక లైబ్రరీ `@buffer.Buffer`, `BytesView` మరియు స్కేలర్ పార్సింగ్ అమలులతో పోల్చుతుంది.

## ఎలా నడపాలి

Native లేదా Wasm-GC పరిస్థితిలో release బెంచ్‌మార్క్‌ను నడపండి:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

బెంచ్‌మార్క్ స్క్రిప్ట్ ద్వారా నడిపి పోలిక చార్ట్‌లు లేదా హాట్‌స్పాట్ విశ్లేషణను అవుట్‌పుట్ చేయండి:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## మూల్యాంకన అంశాలు

- `push_u32_le_4k` / `push_u64_le_4k`：లిటిల్-ఎండియన్ క్రమంలో 32-బిట్ మరియు 64-బిట్ అన్‌సైన్డ్ పూర్ణాంకాలను బ్యాచ్‌గా రాస్తుంది
- `push_bytes_64k` / `push_utf8_4k`：పెద్ద బైట్ స్లైస్‌ను అనుబంధించడం మరియు ASCII/UTF-8 స్ట్రింగ్‌లను ఎన్‌కోడ్‌ చేసి రాస్తుంది
- `frame_mux_4k`：పొడవును తిరిగి నింపే（`patch_uint32_le`）బహుళ-ఫ్రేమ్ బైనరీ ప్యాకెట్ మల్టిప్లెక్సింగ్ రైట్
- `find_byte_4k` / `find_crlf_4k`：`ReadBuf` ఏక-బైట్（`\n`）మరియు లైన్-బ్రేక్（`\r\n`）వేగవంతమైన స్కానింగ్
- `parse_i64_64x18`：`ReadBuf::parse_ascii_int64` ద్వారా ASCII దశాంశ పూర్ణాంకాలను బ్యాచ్‌గా పార్స్ చేస్తుంది
