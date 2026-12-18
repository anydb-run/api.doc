# ihash/bench

Benchmarkssuite for ikke-kryptografisk rasch hashing og nøkkelstrømgenerering, som sammenligner gjennomputten til [ihash](https://github.com/anydb-run/api/tree/main/ihash) med `Hasher` i MoonBit-standardbiblioteket og Rust-referanseimplementeringen.

## Kjøremåte

Kjør release-benchmarken under Native eller Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Kjør Rust-kontrollgruppen og den samlede tverrmålstestningen for MoonBit:

```bash
bun ./ihash/bench/script/run.js
```

Forhåndsvis eller generer sammenligningsdiagrammer i SVG, og kjør ytelsesprofilering:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Testpunkter

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: Sammenligning av hash-gjennomputt mellom `@ihash.hash64` og standardbibliotekets `Hasher` for ulike inngangslengder i byte
- `stream_1m`: Gjennomputten når `@ihash.Stream::fill` kontinuerlig genererer 1 MiB pseudotilfeldig nøkkelstrøm
