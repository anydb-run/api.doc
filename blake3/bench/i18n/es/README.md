# blake3/bench

Suite de benchmark de rendimiento para el hash criptográfico BLAKE3 y la consolidación de subárboles por bloques; mide el rendimiento a través de distintos objetivos y lo compara con las implementaciones oficiales de Rust `blake3` y `b3_tree`.

La biblioteca principal se encuentra en [blake3](https://github.com/anydb-run/api/tree/main/blake3); la herramienta de benchmark genérica está en [bench](https://github.com/anydb-run/api/tree/main/bench).

## Modo de ejecución

Ejecutar el benchmark en modo release bajo Native o Wasm-GC (genera métricas en JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Ejecutar el grupo de control de Rust y la evaluación integral multiobjetivo de MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Vista previa local o generación de gráficos SVG comparativos, así como muestreo de puntos críticos y análisis WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Elementos evaluados

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: rendimiento por solicitud del resumen con `@blake3.hash` para distintos tamaños de entrada
- `hash_blocks_4m`: tiempo que tarda `@blake3.hash_blocks` en generar los hashes de todos los subbloques a partir de una carga útil de gran tamaño
- `merge_root`: tiempo que tarda `@blake3.merge_root` en realizar la consolidación del árbol de Merkle sobre un array de resúmenes de subbloques
