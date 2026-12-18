# ihash/bench

Sraith bhunlíne do hasáil ardlas neamhchriptiúil agus giniúint sruth eochracha, ag cur [ihash](https://github.com/anydb-run/api/tree/main/ihash) i gcomparáid le `Hasher` sa leabharlann chaighdeánach MoonBit agus le cur i bhfeidhm tagartha Rust ó thaobh thróipe de.

## Modhanna rite

Rith na bunlínte `release` faoi Native nó Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rith an grúpa rialaithe Rust agus an measúnú cuimsitheach tras-thosaigh MoonBit:

```bash
bun ./ihash/bench/script/run.js
```

Réamhamharc nó giniúint cairt SVG chomparáideach, agus rith anailíse ar fheidhmíocht:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Táscairí measúnaithe

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: comparáid thróipe digéid idir `@ihash.hash64` agus `Hasher` sa leabharlann chaighdeánach ag fadanna éagsúla beartan ionchuir
- `stream_1m`: thrópacht `@ihash.Stream::fill` agus é ag giniúint 1 MiB de shruth eochracha bréagrandamacha go leanúnach
