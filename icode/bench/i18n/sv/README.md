# icode/bench

Suite för MoonBit-serialiseringsbenchmarks som jämför prestanda och storlek för `icode`, `moonbitlang/protobuf` och standardbiblioteket `@json` på samma datamängd.

## Testdata

- `log`: 10 000 strukturerade åtkomstloggar
- `mesh`: 25 000 3D-triangelnätverk med hörnpunkter
- `minecraft_savedata`: 500 djupt nästlade spelarlager
- `mk48`: 1 000 ramar med realtidsuppdateringar av entiteter och terräng

## Kör utvärdering

Kör release-benchmarken respektive i Native och Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Kör alla kod/avkod-omgångsvalideringar och `@bench`-smoketest:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Prestandaanalys och diagramgenerering

Samla in hotspotsprover från Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Exportera Wasm-GC:s textbaserade mellanformat (WAT) för analys av inlining och gränskontroller:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Förhandsgranska lokalt eller ladda upp SVG-diagrammet som jämför de tre biblioteken och uppdatera utvärderingsdokumentationen:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
