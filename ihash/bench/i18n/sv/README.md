# ihash/bench

Benchmarksvit för snabba icke-kryptografiska hashar och nyckelströmgenerering som jämför genomströmning mellan [ihash](https://github.com/anydb-run/api/tree/main/ihash), MoonBits standardbibliotek `Hasher` och referensimplementationen i Rust.

## Körning

Kör release-benchmarken i Native eller Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Kör Rust-kontrollgruppen och MoonBits cross-target-utvärdering:

```bash
bun ./ihash/bench/script/run.js
```

Förhandsgranska eller generera jämförande SVG-diagram samt kör prestandaprofilering:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Utvärderingsmoment

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: Genomströmning av hashning mellan `@ihash.hash64` och standardbibliotekets `Hasher` vid olika indatalängder i byte
- `stream_1m`: Genomströmning när `@ihash.Stream::fill` kontinuerligt genererar 1 MiB pseudoslumpmässig nyckelström
