# icode/bench

MoonBit-Serialisierung-Benchmarksuite, die unter identischen Datensätzen die Leistung und den Speicherbedarf von `icode`, `moonbitlang/protobuf` und der Standardbibliothek `@json` vergleicht.

## Testdatensätze

- `log`: 10.000 strukturierte Zugriffsprotokolle
- `mesh`: 25.000 3D-Dreiecks-Vertex-Netze
- `minecraft_savedata`: 500 tief verschachtelte Spieler-Speicherstände
- `mk48`: 1.000 Echtzeit-Frames mit Entitäts- und Geländedaten

## Benchmark-Ausführung

Führen Sie den Release-Benchmark jeweils unter Native und Wasm-GC aus:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Führen Sie alle Roundtrip-Validierungen für Kodierung/Dekodierung sowie die `@bench`-Smoke-Tests aus:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Leistungsanalyse und Diagrammerstellung

Erfassen Sie Hotspot-Samples mit dem Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Exportieren Sie den Wasm-GC-Text-Zwischencode (WAT), um Inlining und Grenzwertprüfungen zu analysieren:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Betrachten Sie die SVG-Vergleichsdiagramme der drei Bibliotheken lokal oder laden Sie sie hoch und aktualisieren Sie die Benchmark-Dokumentation:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
