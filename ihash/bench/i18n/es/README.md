# ihash/bench

Suite de referencia para hash de alta velocidad no criptográfico y generación de flujos de claves, que compara el rendimiento de [ihash](https://github.com/anydb-run/api/tree/main/ihash) con el `Hasher` de la biblioteca estándar de MoonBit y la implementación de referencia en Rust.

## Modo de ejecución

Ejecutar el benchmark de release en Native o Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Ejecutar el grupo de control en Rust y la evaluación integral multiplataforma de MoonBit:

```bash
bun ./ihash/bench/script/run.js
```

Vista previa o generación de gráficos SVG comparativos, así como ejecución del análisis de rendimiento:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Elementos evaluados

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: comparación del rendimiento de resumen de `@ihash.hash64` y el `Hasher` de la biblioteca estándar con diferentes longitudes de entrada en bytes
- `stream_1m`: rendimiento de `@ihash.Stream::fill` al generar de forma continua 1 MiB de flujo de claves pseudorandómicas
