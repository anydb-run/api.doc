# ihash/bench

Benchmark-suite voor niet-cryptografische, snelle hashing en sleutelstroomgeneratie, die de doorvoer van [ihash](https://github.com/anydb-run/api/tree/main/ihash) vergelekt met de `Hasher`-standaardbibliotheek van MoonBit en de referentie-implementatie in Rust.

## Uitvoeringswijze

Voer de release-benchmark uit onder Native of Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Voer de Rust-controlegroep en de cross-target-evaluatie van MoonBit uit:

```bash
bun ./ihash/bench/script/run.js
```

Bekijk of genereer de vergelijkende SVG-grafiek en voer de prestatieanalyse uit:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Beoordeelde onderdelen

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: vergelijking van de hash-doorvoer tussen `@ihash.hash64` en de standaardbibliotheek `Hasher` bij verschillende invoerlengtes in bytes
- `stream_1m`: doorvoer van `@ihash.Stream::fill` bij het continu genereren van 1 MiB pseudowillekeurige sleutelstroom
