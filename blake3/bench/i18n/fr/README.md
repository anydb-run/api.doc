# blake3/bench

Suite de benchmarking des performances de hachage cryptographique et de fusion d'arbres de sous-blocs BLAKE3, mesurant le débit inter-cibles et comparant les résultats avec les bibliothèques officielles Rust `blake3` et `b3_tree`.

La bibliothèque principale se trouve dans [blake3](https://github.com/anydb-run/api/tree/main/blake3), et l'outil de benchmarking générique est disponible dans [bench](https://github.com/anydb-run/api/tree/main/bench).

## Mode d'exécution

Exécuter le benchmark en mode release sous Native ou Wasm-GC (affiche les métriques au format JSON) :

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Exécuter le groupe de comparaison Rust ainsi que l'évaluation complète inter-cibles MoonBit :

```bash
bun ./blake3/bench/script/run.js
```

Apercevoir localement ou générer des graphiques SVG comparatifs, ainsi qu'exécuter l'échantillonnage des points chauds et l'analyse WAT :

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Éléments évalués

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m` : débit par appel de `@blake3.hash` pour différentes tailles d'entrée
- `hash_blocks_4m` : temps nécessaire à `@blake3.hash_blocks` pour produire les hachages de tous les sous-blocs sur une charge utile volumineuse
- `merge_root` : temps nécessaire à `@blake3.merge_root` pour effectuer la fusion en arbre de Merkle d'un tableau de résumés de sous-blocs
