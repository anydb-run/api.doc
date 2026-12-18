# icode/bench

De MoonBit-serialisatiebenchmarksuite, die op eenzelfde dataset de prestaties en de grootte van `icode`, `moonbitlang/protobuf` en de standaardbibliotheek `@json` met elkaar vergelijkt.

## Testdatasets

- `log`: 10.000 gestructureerde toegangslogs
- `mesh`: 25.000 3D-driehoeksvertexmasks
- `minecraft_savedata`: 500 diep geneste spelerarchieven
- `mk48`: 1.000 realtime-entiteits- en terreinupdateframes

## Evaluatie uitvoeren

Voer de release-benchmarks respectievelijk in de Native- en de Wasm-GC-omgeving uit:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Voer alle round-trip coderings- en decoderingsvalidaties en de `@bench`-smoketest uit:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Prestatie-analyse en grafiekgeneratie

Verzamel hotspotmonsters uit de Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Exporteer de Wasm-GC-textuele tussencode (WAT) om inlining en grenscontroles te analyseren:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Bekijk de SVG-vergelijkingsgrafieken van de drie bibliotheken lokaal of upload ze, en werk het evaluatiedocument bij:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
