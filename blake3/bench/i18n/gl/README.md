# blake3/bench

Conxunto de probas de rendemento para o hash criptográfico e a fusión de subárbores por bloques de BLAKE3, que mide o ancho de banda entre obxectivos e o compara coas bibliotecas oficiais de Rust `blake3` e `b3_tree`.

A biblioteca principal atópase en [blake3](https://github.com/anydb-run/api/tree/main/blake3), e a ferramenta xeral de probas de rendemento está en [bench](https://github.com/anydb-run/api/tree/main/bench).

## Modo de execución

Executa as probas de versión release baixo Native ou Wasm-GC (xera métricas en JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Executa o grupo de control de Rust e a avaliación abrangente entre obxectivos de MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Visualiza localmente ou xera gráficos SVG comparativos, así como executa mostraxes dos puntos críticos e análise WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Probas realizadas

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: rendemento por execución dun único resumo con `@blake3.hash` para distintos tamaños de entrada
- `hash_blocks_4m`: tempo que tarda `@blake3.hash_blocks` en xerar os hashes de todos os subbloques ao procesar cargas útiles de gran tamaño
- `merge_root`: tempo que tarda `@blake3.merge_root` en realizar a fusión mediante unha árbore de Merkle sobre un array de resumos de subbloques
