# buf/bench

Suite de referenciació d'alt rendiment per a búfers de bytes i escaneig sense còpies, que posa [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` i `ReadBuf`) en comparació amb `@buffer.Buffer`, `BytesView` i les implementacions d'anàlisi escalar de la biblioteca estàndard.

## Com executar-la

Executeu els benchmarks de versió de publicació en entorn Native o Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Executeu-los mitjançant l'script de referència per generar gràfics comparatius o perfils dels punts calents:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Proves d'avaluació

- `push_u32_le_4k` / `push_u64_le_4k`: escriptura en massa d'enters sense signe de 32 i 64 bits en ordre little-endian
- `push_bytes_64k` / `push_utf8_4k`: afegiment de talls grans de bytes i escriptura codificada de cadenes ASCII/UTF-8
- `frame_mux_4k`: escriptura multiplexada de paquets binaris amb múltiples trames i reompliment de longitud mitjançant `patch_uint32_le`
- `find_byte_4k` / `find_crlf_4k`: escaneig ràpid amb `ReadBuf` d'un únic byte (`\n`) i de la seqüència de retorn de carro (`\r\n`)
- `parse_i64_64x18`: anàlisi en massa d'enters decimals ASCII mitjançant `ReadBuf::parse_ascii_int64`
