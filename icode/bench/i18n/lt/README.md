# icode/bench

MoonBit serializavimo našumo testavimo rinkinys, kuriame naudojant tą patį duomenų rinkinį lyginama `icode`, `moonbitlang/protobuf` ir standartinės bibliotekos `@json` našumas bei dydis.

## Testavimo duomenų rinkiniai

- `log`: 10 tūkst. struktūruotų prieigos žurnalo įrašų
- `mesh`: 25 tūkst. 3D trikampių viršūnių tinklelio
- `minecraft_savedata`: 500 giliai įdėtų žaidėjų išsaugojimų
- `mk48`: 1 tūkst. realaus laiko esybių ir vietovės atnaujinimų kadrų

## Vertinimo vykdymas

Paleiskite „release" našumo testus atskirai „Native" ir „Wasm-GC" aplinkose:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Paleiskite visus kodavimo ir dekodavimo dvigubo patikrinimo bei `@bench` dūmo testus:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Našumo analizė ir diagramų generavimas

Surinkite „Native Time Profiler" aktyvių vietų mėginius (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Eksportuokite „Wasm-GC" tekstinį tarpinį kodą (WAT), kad išanalizuotumėte įterptinius ir ribų patikrinimus:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Vietoje peržiūrėkite arba įkelkite trijų bibliotekų palyginimo SVG diagramą ir atnaujinkite vertinimo dokumentaciją:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
