# blake3/bench

Kîtê benchmarkê ya performansa hashkirina kriptografîk a BLAKE3 û yekkirina binêdarên parçeyan；kapasîteya derbasbûnê ya li ser armancên cuda dipîve û bi `blake3` û `b3_tree`-a fermî ya Rust re berawird dike.

Pirtûkxaneya bingehîn li [blake3](https://github.com/anydb-run/api/tree/main/blake3) ye；amûrên giştî yên benchmarkê li [bench](https://github.com/anydb-run/api/tree/main/bench) bin.

## Awayê xebitandinê

Di bin Native an Wasm-GC de benchmarka releaseê bixebitînin（pîvanên JSON derdixin）：

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Koma kontrolê ya Rust û nirxandina giştî ya MoonBit li ser armancên cuda bixebitînin：

```bash
bun ./blake3/bench/script/run.js
```

Di herêmî de pêşdîtinê bikin an nexşeyên SVG yên berawirdkirinê çêkin，herwiha nimûnegirtina xalên germ û analîza WAT bixebitînin：

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Projeyên nirxandinê

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`：kapasîteya derbasbûnê ya yekcarî ya `@blake3.hash` bi mezinahiyên cuda yên têketinê
- `hash_blocks_4m`：dema ku `@blake3.hash_blocks` hemû hashên binparçeyan ji barê mezin derdixe
- `merge_root`：dema ku `@blake3.merge_root` yekkirina dara Merkle li ser rêzeke xulasayên binparçeyan pêk tîne
