# buf/bench

Kit de benchmark de alto desempenho para buffers de bytes e varredura com zero cópia, comparando [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` e `ReadBuf`) com a biblioteca padrão `@buffer.Buffer`, `BytesView` e implementações de análise escalar.

## Como executar

Execute o benchmark de release em Native ou Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Execute através do script de benchmark para gerar gráficos comparativos ou analisar os pontos críticos:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Itens avaliados

- `push_u32_le_4k` / `push_u64_le_4k`: gravação em lote de inteiros sem sinal de 32 e 64 bits em ordem little-endian
- `push_bytes_64k` / `push_utf8_4k`: anexação de grandes fatias de bytes e gravação de codificação de strings ASCII/UTF-8
- `frame_mux_4k`: gravação de multiplexação de pacotes binários com múltiplos frames e preenchimento de comprimento (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: varredura rápida de um único byte (`\n`) e de sequências de nova linha (`\r\n`) em `ReadBuf`
- `parse_i64_64x18`: análise em lote de inteiros decimais ASCII com `ReadBuf::parse_ascii_int64`
