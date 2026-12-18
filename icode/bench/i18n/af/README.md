# icode/bench

MoonBit-serialiseringsprestasietoetsuite wat onder dieselfde datastelle die prestasie en grootte van `icode`, `moonbitlang/protobuf` en die standaardbiblioteek `@json` vergelyk.

## Toetsdatastelle

- `log`: 10 000 gestruktureerde toegangsligte
- `mesh`: 25 000 3D-driehoekshoekpuntroosters
- `minecraft_savedata`: 500 diep geneste spelerberginge
- `mk48`: 1 000 realtyd-entiteits- en terreinopdateringsrame

## Prestasie-evaluasies uitvoer

Voer die release-prestasietoetse onderskeidelik onder Native en Wasm-GC uit:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Voer alle kodeer-/dekodeer-terugkoppeltoetse en `@bench`-rooktoetse uit:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Prestasie-analise en grafiekgenerering

Versamel Native Time Profiler-hotspotmonsters (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Voer Wasm-GC-teksttussenkode (WAT) uit om inlyning en grensbeveiligingstoetse te ontleed:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Voorskou plaaslik of laai die SVG-grafiek wat die drie biblioteke vergelyk, en werk die evaluasiedokumentasie by:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
