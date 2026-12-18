# blake3/bench

Suite di benchmark sulle prestazioni dell'hashing crittografico BLAKE3 e della fusione di sottoalberi a blocchi, che misura il throughput tra target diversi e lo confronta con le implementazioni ufficiali Rust `blake3` e `b3_tree`.

La libreria principale si trova in [blake3](https://github.com/anydb-run/api/tree/main/blake3); lo strumento di benchmark generico è disponibile in [bench](https://github.com/anydb-run/api/tree/main/bench).

## Modalità di esecuzione

Eseguire i benchmark in release su Native o Wasm-GC (output delle metriche in JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Eseguire il gruppo di controllo Rust e la valutazione complessiva cross-target di MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Anteprima locale o generazione di grafici SVG comparativi, nonché esecuzione del profiling dei punti critici e dell'analisi WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Progetti valutati

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: throughput per singola digest di `@blake3.hash` con diverse dimensioni di input
- `hash_blocks_4m`: tempo impiegato da `@blake3.hash_blocks` per produrre gli hash di tutti i sottoblocchi su un payload di grandi dimensioni
- `merge_root`: tempo impiegato da `@blake3.merge_root` per eseguire la fusione Merkle su un array di digest di sottoblocchi
