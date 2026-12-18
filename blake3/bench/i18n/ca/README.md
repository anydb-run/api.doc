# blake3/bench

Conjunt de proves de rendiment per a l'hasheig criptogràfic de BLAKE3 i la fusió de subarbres per blocs; mesura el rendiment entre plataformes i el compara amb les implementacions oficials de Rust `blake3` i `b3_tree`.

La biblioteca principal es troba a [blake3](https://github.com/anydb-run/api/tree/main/blake3); les eines genèriques de benchmarking es troben a [bench](https://github.com/anydb-run/api/tree/main/bench).

## Com executar-lo

Executeu el benchmark de versió release sota Native o Wasm-GC (genera mètriques en JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Executeu el grup de referència de Rust i la comparativa integral entre plataformes de MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Visualitzeu localment o genereu gràfics SVG comparatius, i executeu mostres de punts calents i anàlisi WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Proves incloses

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: rendiment per segon d'una única ressenya de `@blake3.hash` amb diferents mides d'entrada
- `hash_blocks_4m`: temps necessari perquè `@blake3.hash_blocks` generi els hashs de tots els subblocs en càrregues de dades grans
- `merge_root`: temps necessari perquè `@blake3.merge_root` executi la fusió en arbre de Merkle sobre una matriu de ressenyes de subblocs
