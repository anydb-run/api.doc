# blake3/bench

BLAKE3 — un set de benchmark-uri pentru performanța hash-ului criptografic și a fuziunii subarborilor pe blocuri, care măsoară debitul cross-target și îl compară cu implementările oficiale Rust `blake3` și `b3_tree`.

Biblioteca principală se află în [blake3](https://github.com/anydb-run/api/tree/main/blake3), iar instrumentul general de benchmarking este disponibil în [bench](https://github.com/anydb-run/api/tree/main/bench).

## Mod de rulare

Rulați benchmark-ul în modul release pe Native sau Wasm-GC (se vor genera indicatori JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rulați grupul de control Rust și evaluarea completă cross-target pentru MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Previzualizați local sau generați diagrame SVG comparative, precum și rulați profilarea punctelor critice și analiza WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Proiecte evaluate

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: debitul pe o singură rulare al `@blake3.hash` pentru diferite dimensiuni ale datelor de intrare
- `hash_blocks_4m`: timpul necesar pentru ca `@blake3.hash_blocks` să returneze toate hash-urile sub-blocurilor pe un payload de dimensiuni mari
- `merge_root`: timpul necesar pentru ca `@blake3.merge_root` să execute fuziunea Merkle a unui tablou de rezumate ale sub-blocurilor
