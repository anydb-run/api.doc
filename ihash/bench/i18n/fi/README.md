# ihash/bench

Ei-kryptografisen nopean hajautuksen ja avainvirran luonnin suorituskykytestipaketti, joka vertaa [ihash](https://github.com/anydb-run/api/tree/main/ihash)-kirjaston läpimenoa MoonBitin vakiokirjaston `Hasher`-toteutukseen ja Rust-referenssitoteutukseen.

## Suorittaminen

Suorita release-vertailutestit Native- tai Wasm-GC-ympäristössä:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Suorita Rust-vertailuryhmä sekä MoonBitin kattava arviointi eri kohdealustoilla:

```bash
bun ./ihash/bench/script/run.js
```

Esikatsele tai luo vertailevia SVG-kaavioita sekä suorita suorituskykyprofilointi:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Suorituskykytestit

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: `@ihash.hash64`-funktion ja vakiokirjaston `Hasher`-toteutuksen tiivistelaskennan läpimenon vertailu eri syötteen tavupituuksilla
- `stream_1m`: `@ihash.Stream::fill`-metodin läpimeno 1 MiB:n pseudosatunnaisen avainvirran jatkuvassa luonnissa
