# ihash/bench

Nekriptografinio greitojo maišos ir raktų srauto generavimo etaloninių testų rinkinys, palyginantis [ihash](https://github.com/anydb-run/api/tree/main/ihash) našumą su MoonBit standartinės bibliotekos `Hasher` ir Rust etalonine implementacija.

## Paleidimo būdai

Paleiskite „release" etaloninius testus Native arba Wasm-GC aplinkoje:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Paleiskite Rust kontrolinę grupę ir išsamų MoonBit vertinimą skirtingoms platformoms:

```bash
bun ./ihash/bench/script/run.js
```

Peržiūrėkite arba sugeneruokite palyginamąją SVG diagramą bei paleiskite našumos analizę:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Vertinami rodikliai

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: skirtingais įvesties baitų ilgiais `@ihash.hash64` ir standartinės bibliotekos `Hasher` maišos našumo palyginimas
- `stream_1m`: `@ihash.Stream::fill` našumas nuosekliai generuojant 1 MiB pseudotikslų raktų srautą
