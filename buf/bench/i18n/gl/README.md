# buf/bench

Conxunto de probas de referencia para búferes de bytes de alto rendemento e escaneo sen copia, que compara [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` e `ReadBuf`) coa biblioteca estándar `@buffer.Buffer`, `BytesView` e implementacións de análise escalar.

## Modo de execución

Executa as probas de referencia en modo release baixo Native ou Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Executa o script de probas para xerar gráficos comparativos ou analizar os puntos críticos:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Elementos avaliados

- `push_u32_le_4k` / `push_u64_le_4k`: escritura por lotes de enteiros sen signo de 32 e 64 bits en orde little-endian
- `push_bytes_64k` / `push_utf8_4k`: adición de grandes fragmentos de bytes e escritura mediante codificación de cadeas ASCII/UTF-8
- `frame_mux_4k`: escritura multiplexada de paquetes binarios con múltiples fotogramas e recheo posterior da lonxitude (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: escaneo de alta velocidade en `ReadBuf` dun único byte (`\n`) e dunha secuencia de nova liña (`\r\n`)
- `parse_i64_64x18`: análise por lotes de enteiros decimais ASCII mediante `ReadBuf::parse_ascii_int64`
