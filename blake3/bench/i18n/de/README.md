# blake3/bench

BLAKE3-Kryptohash- und Teilbaum-Zusammenführungs-Benchmark-Suite zur Messung des plattformübergreifenden Durchsatzes mit Vergleich zu den offiziellen Rust-Bibliotheken `blake3` und `b3_tree`.

Die Kernbibliothek befindet sich unter [blake3](https://github.com/anydb-run/api/tree/main/blake3), das allgemeine Benchmark-Tool unter [bench](https://github.com/anydb-run/api/tree/main/bench).

## Ausführung

Release-Benchmarks unter Native oder Wasm-GC ausführen (gibt JSON-Metriken aus):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust-Kontrollgruppe und MoonBit-Querschnittstest über alle Zielplattformen ausführen:

```bash
bun ./blake3/bench/script/run.js
```

Lokale Vorschau oder Generierung eines vergleichenden SVG-Diagramms sowie Hotspot-Sampling und WAT-Analyse:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Benchmarks

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: Durchsatz einzelner Hash-Berechnungen von `@blake3.hash` bei unterschiedlichen Eingabegrößen
- `hash_blocks_4m`: Zeitbedarf von `@blake3.hash_blocks` für die Ausgabe aller Teilblock-Hashes bei großen Datenlasten
- `merge_root`: Zeitbedarf von `@blake3.merge_root` für die Merkle-Baum-Zusammenführung eines Arrays von Teilblock-Hashes
