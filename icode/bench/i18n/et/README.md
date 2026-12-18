# icode/bench

MoonBiti serialiseerimise võrdlustestide komplekt, mis võrdleb sama andmestikuga `icode`, `moonbitlang/protobuf` ja standardraamatukogu `@json` jõudlust ning suurust.

## Testandmestik

- `log`: 10 000 struktureeritud juurdepääsulogisündmust
- `mesh`: 25 000 3D kolmnurga tipust koosnev võrk
- `minecraft_savedata`: 500 sügavalt põimitud mängija salvestust
- `mk48`: 1000 reaalajas üksuste ja maastiku uuendusraami

## Jõudlusmõõtmiste käivitamine

Käivitage release-võrdlusmõõtmid eraldi Native ja Wasm-GC keskkonnas:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Käivitage kõik kodeerimis- ja dekodeerimisringi kontrollid ning `@bench` suitsutestid:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Jõudluse analüüs ja diagrammide genereerimine

Koguge Native Time Profileri kuumtsoonide proove (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Ekspordige Wasm-GC tekstivahemärgistus (WAT) sisestamise ja piirangute kontrolli analüüsimiseks:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Vaadake kohapeal või laadige üles kolme raamatukogu võrdlev SVG-diagramm ning uuendage testidokumentatsiooni:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
