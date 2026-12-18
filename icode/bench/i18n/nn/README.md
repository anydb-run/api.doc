# icode/bench

MoonBit-serialiseringsbenchmark-pakke som samanliknar ytelse og storleik for `icode`, `moonbitlang/protobuf` og standardbiblioteket `@json` på same datasett.

## Testdatasett

- `log`: 10 000 strukturerte tilgangsloggar
- `mesh`: 25 000 3D-triangelnettverk med hjørnepunkt
- `minecraft_savedata`: 500 djupt fletta spelarlagringsfiler
- `mk48`: 1 000 sanntidsrammer med oppdateringar av entitetar og terreng

## Utføring av evalueringa

Kjør release-benchmarken i Native og Wasm-GC kvar for seg:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Kjør alle rundreisesjekkane for kodering og dekoding samt røyktestane for `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Ytelsesanalyse og generering av diagram

Samle inn varmepunktprøver frå Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Eksporter WAT-mellomkoden for Wasm-GC for å analysere inline-kall og grensesjekk:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Vis SVG-diagrammet med samanlikning av dei tre biblioteka lokalt, eller last det opp og oppdater evalueringdokumentasjonen:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
