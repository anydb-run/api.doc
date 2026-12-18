# buf/bench

Kit de referencia de búferes de bytes de alto rendimiento y escaneo sin copia, que compara [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` y `ReadBuf`) con `@buffer.Buffer` de la biblioteca estándar, `BytesView` e implementaciones de análisis escalar.

## Modo de ejecución

Ejecutar las pruebas de referencia en modo release bajo Native o Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Ejecutar mediante el script de referencia y generar gráficos comparativos o analizar los puntos críticos:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Elementos evaluados

- `push_u32_le_4k` / `push_u64_le_4k`: escritura por lotes de enteros sin signo de 32 y 64 bits en orden little-endian
- `push_bytes_64k` / `push_utf8_4k`: adición de grandes fragmentos de bytes y escritura codificada de cadenas ASCII/UTF-8
- `frame_mux_4k`: escritura multiplexada de paquetes binarios con múltiples tramas y relleno de longitud (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: escaneo rápido en `ReadBuf` de un solo byte (`\n`) y de secuencias de salto de línea (`\r\n`)
- `parse_i64_64x18`: análisis por lotes de enteros decimales ASCII mediante `ReadBuf::parse_ascii_int64`
