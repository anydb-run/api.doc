# ihash/bench

Криптографиягә бәйле булмаган югары тизлектәге хэш һәм ачым агымы генерацияләү эталон комплекты, [ihash](https://github.com/anydb-run/api/tree/main/ihash) белән MoonBit стандарт китапханәсенең `Hasher` классын һәм Rust референс реализациясен чагыштырып җитештерүчәнлекне билгеләү.

## Эшләтү ысулы

Native яки Wasm-GC шартларында release эталон сынавын эшләтү:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rust контрол төркемен һәм MoonBitның төрле максат платформаларындагы комплекслы бәяләвен эшләтү:

```bash
bun ./ihash/bench/script/run.js
```

Чагыштыру SVG-диаграммасын алдан карау яки булдыру, шулай ук җитештерүчәнлекне анализлау:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Бәяләү параметрлары

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: төрле кертем байт озынлыкларында `@ihash.hash64` белән стандарт китапханәдәге `Hasher` хэш-агым җитештерүчәнлеген чагыштыру
- `stream_1m`: `@ihash.Stream::fill` аша даими 1 MiB ялган очраклы ачым агымы генерацияләү җитештерүчәнлеге
