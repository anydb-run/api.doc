# icode/bench

MoonBit-serialiseringsbenchmark-suit, der sammenligner `icode`, `moonbitlang/protobuf` og standardbiblioteket `@json` med hensyn til ydeevne og størrelse på samme datasæt.

## Testdatasæt

- `log`: 10.000 strukturerede adgangslogoptegnelser
- `mesh`: 25.000 3D-triangelhjørnepunkter i et netværk
- `minecraft_savedata`: 500 dybt indlejrede spillersparedata
- `mk48`: 1.000 realtidsrammer med opdateringer af entiteter og terræn

## Kørsel af evalueringen

Kør release-benchmarks separat under Native og Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Kør alle round-trip-kodnings-/afkodningstjek og `@bench`-røgtest:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Ydeevneprofiling og generering af diagrammer

Indsaml hotspotsamples fra Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Eksportér Wasm-GC-tekstmellemkode (WAT) for at analysere inline-udvidelse og grænsekontrol:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Se SVG-diagrammet med sammenligning af de tre biblioteker lokalt eller upload det, og opdater evalueringsdokumentationen:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
