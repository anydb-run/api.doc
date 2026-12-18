# buf/bench

Zestaw benchmarków do skanowania wysokowydajnych buforów bajtowych i kopiowania zerowego, porównujący [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` i `ReadBuf`) ze standardową biblioteką `@buffer.Buffer`, `BytesView` oraz implementacjami parsowania skalarów.

## Sposób uruchamiania

Uruchom benchmark w trybie release w środowisku Native lub Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Uruchom za pomocą skryptu benchmarkowego, aby wygenerować wykresy porównawcze lub zidentyfikować hot spoty:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Testowane operacje

- `push_u32_le_4k` / `push_u64_le_4k`: masowe zapisy 32-bitowych i 64-bitowych liczb całkowitych bez znaku w porządku little-endian
- `push_bytes_64k` / `push_utf8_4k`: dołączanie dużych fragmentów bajtowych oraz zapis kodowania ciągów znaków ASCII/UTF-8
- `frame_mux_4k`: wielokrotne zapisy binarnych pakietów z wieloma ramkami, z uzupełnieniem długości za pomocą `patch_uint32_le`
- `find_byte_4k` / `find_crlf_4k`: szybkie skanowanie w `ReadBuf` pojedynczego bajtu (`\n`) oraz sekwencji nowej linii (`\r\n`)
- `parse_i64_64x18`: masowe parsowanie dziesiętnych liczb całkowitych ASCII za pomocą `ReadBuf::parse_ascii_int64`
