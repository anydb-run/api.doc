# ihash/bench

Suite de référence pour le hachage haute vitesse non cryptographique et la génération de flux de clés, comparant le débit de [ihash](https://github.com/anydb-run/api/tree/main/ihash) avec celui de `Hasher` de la bibliothèque standard MoonBit et de l'implémentation de référence en Rust.

## Mode d'exécution

Exécuter les benchmarks en version release sous Native ou Wasm-GC :

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Exécuter le groupe de contrôle Rust et l'évaluation complète multi-cibles de MoonBit :

```bash
bun ./ihash/bench/script/run.js
```

Aperçu ou génération des diagrammes SVG comparatifs, ainsi que lancement de l'analyse des performances :

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Éléments évalués

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m` : comparaison du débit de hachage de `@ihash.hash64` et de `Hasher` de la bibliothèque standard pour différentes longueurs d'entrée en octets
- `stream_1m` : débit de génération continue d'un flux de clés pseudo-aléatoires de 1 MiB via `@ihash.Stream::fill`
