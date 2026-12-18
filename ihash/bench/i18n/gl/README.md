# ihash/bench

Conxunto de referencia para xeración de hashes rápidos non criptográficos e fluxos de claves; compara o rendemento de [ihash](https://github.com/anydb-run/api/tree/main/ihash) co `Hasher` da biblioteca estándar de MoonBit e coa implementación de referencia en Rust.

## Modo de execución

Executa as probas de referencia en modo release baixo Native ou Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Executa o grupo de control en Rust e a avaliación abrangente multiobxectivo de MoonBit:

```bash
bun ./ihash/bench/script/run.js
```

Visualiza ou xera gráficos SVG comparativos e executa o perfilado de rendemento:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Probas de avaliación

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: comparación do rendemento de resumo de `@ihash.hash64` e do `Hasher` da biblioteca estándar con distintas lonxitudes de entrada en bytes
- `stream_1m`: rendemento de `@ihash.Stream::fill` ao xerar de forma continua 1 MiB de fluxo de claves pseudoaleatorias
