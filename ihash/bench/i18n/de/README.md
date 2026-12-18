# ihash/bench

Nicht-kryptografische Benchmark-Suite für Hochgeschwindigkeits-Hashing und Schlüsselstromgenerierung, die [ihash](https://github.com/anydb-run/api/tree/main/ihash) mit dem `Hasher` der MoonBit-Standardbibliothek und der Rust-Referenzimplementierung hinsichtlich des Durchsatzes vergleicht.

## Ausführung

Release-Benchmarks unter Native oder Wasm-GC ausführen:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rust-Kontrollgruppe und MoonBit-Querschnittsvergleich über Zielplattformen ausführen:

```bash
bun ./ihash/bench/script/run.js
```

Vergleichendes SVG-Diagramm anzeigen oder generieren sowie eine Leistungsanalyse ausführen:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Bewertungstests

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: Vergleich des Digest-Durchsatzes von `@ihash.hash64` und dem `Hasher` der Standardbibliothek bei unterschiedlichen Eingabe-Byte-Längen
- `stream_1m`: Durchsatz von `@ihash.Stream::fill` bei der kontinuierlichen Generierung eines 1 MiB großen Pseudozufallsschlüsselstroms
