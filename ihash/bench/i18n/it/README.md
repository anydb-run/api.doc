# ihash/bench

Kit di benchmark per l'hashing ad alta velocità non crittografico e la generazione di flussi di chiave, che confronta il throughput di [ihash](https://github.com/anydb-run/api/tree/main/ihash) con il `Hasher` della libreria standard di MoonBit e l'implementazione di riferimento in Rust.

## Modalità di esecuzione

Esecuzione dei benchmark in release su Native o Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Esecuzione del gruppo di controllo in Rust e della valutazione complessiva cross-target di MoonBit:

```bash
bun ./ihash/bench/script/run.js
```

Anteprima o generazione di grafici SVG di confronto ed esecuzione dell'analisi delle prestazioni:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Voci di valutazione

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: confronto del throughput di digest tra `@ihash.hash64` e il `Hasher` della libreria standard a diverse lunghezze di input in byte
- `stream_1m`: throughput di `@ihash.Stream::fill` nella generazione continua di 1 MiB di flusso di chiave pseudo-casuale
