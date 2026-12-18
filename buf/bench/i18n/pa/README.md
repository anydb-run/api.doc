# buf/bench

ਉੱਚ-ਪ੍ਰਦਰਸ਼ਨ ਬਾਈਟ ਬਫ਼ਰ ਅਤੇ ਜ਼ੀਰੋ-ਕੌਪੀ ਸਕੈਨਿੰਗ ਬੈਂਚਮਾਰਕ ਸੂਟ, ਜੋ [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` ਅਤੇ `ReadBuf`) ਦੀ ਤੁਲਨਾ ਮਿਆਰੀ ਲਾਇਬ੍ਰੇਰੀ ਦੇ `@buffer.Buffer`, `BytesView` ਅਤੇ ਸਕੇਲਰ ਪਾਰਸਿੰਗ ਕਾਰਜਾਨਵਿਯਾਂ ਨਾਲ ਕਰਦਾ ਹੈ।

## ਚਲਾਉਣ ਦਾ ਢੰਗ

Native ਜਾਂ Wasm-GC ਹੇਠ release ਬੈਂਚਮਾਰਕ ਚਲਾਓ:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

ਬੈਂਚਮਾਰਕ ਸਕ੍ਰਿਪਟ ਰਾਹੀਂ ਚਲਾਓ ਅਤੇ ਤੁਲਨਾਤਮਕ ਚਾਰਟ ਜਾਂ ਪ੍ਰੋਫਾਈਲ ਕੀਤੇ ਹਾਟਸਪਾਟ ਆਉਟਪੁੱਟ ਕਰੋ:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## ਮੁਲਾਂਕਣ ਪ੍ਰੋਜੈਕਟ

- `push_u32_le_4k` / `push_u64_le_4k`: ਲਿਟਲ-ਐਂਡੀਅਨ ਕ੍ਰਮ ਵਾਲੇ 32-ਬਿੱਟ ਅਤੇ 64-ਬਿੱਟ ਅਸੰਕੇਤਿਤ ਪੂਰਨ ਅੰਕਾਂ ਨੂੰ ਬੈਚ ਵਿੱਚ ਲਿਖਣਾ
- `push_bytes_64k` / `push_utf8_4k`: ਵੱਡੇ ਬਾਈਟ ਸਲਾਈਸ ਜੋੜਨਾ ਅਤੇ ASCII/UTF-8 ਸਟਰਿੰਗਾਂ ਦਾ ਕੋਡਿੰਗ ਲਿਖਣਾ
- `frame_mux_4k`: ਲੰਬਾਈ ਪਿੱਛੋਂ ਭਰਨ (`patch_uint32_le`) ਵਾਲੇ ਬਹੁ-ਫਰੇਮ ਬਾਈਨਰੀ ਪੈਕੇਟ ਮਲਟੀਪਲੈਕਸ ਲਿਖਣਾ
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf` ਵਿੱਚ ਇੱਕ ਬਾਈਟ (`\n`) ਅਤੇ ਲਾਈਨ-ਬ੍ਰੇਕ (`\r\n`) ਦੀ ਤੇਜ਼ ਸਕੈਨਿੰਗ
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` ਰਾਹੀਂ ASCII ਦਸ਼ਮਲਵੀ ਪੂਰਨ ਅੰਕਾਂ ਨੂੰ ਬੈਚ ਵਿੱਚ ਪਾਰਸ ਕਰਨਾ
