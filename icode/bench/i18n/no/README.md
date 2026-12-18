# icode/bench

MoonBit-serieringsbenchmarkpakke som sammenligner ytelse og størrelse for `icode`, `moonbitlang/protobuf` og standardbiblioteket `@json` på samme datasett.

## Testdatasett

- `log`: 10 000 strukturerte tilgangslogger
- `mesh`: 25 000 3D-trekanter i et verteksnnett
- `minecraft_savedata`: 500 dypt nøstede spillerebevaringsfiler
- `mk48`: 1 000 sanntidsrammer med oppdateringer av entiteter og terreng

## Kjøring av evaluering

Kjør release-benchmarken i henholdsvis Native og Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Kjør alle rundkjøringstester for kodning/avkoding samt `@bench`-røyktestene:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Ytelsesprofilering og diagramgenerering

Samle inn hot-spot-prøver fra Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Eksporter Wasm-GC-tekstmellomkode (WAT) for å analysere inlining og grensesjekker:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Vis SVG-diagrammet med sammenligning av de tre bibliotekene lokalt, eller last det opp og oppdater evalueringsdokumentasjonen:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
