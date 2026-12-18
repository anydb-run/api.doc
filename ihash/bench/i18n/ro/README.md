# ihash/bench

Set de benchmark pentru hash-uri rapide non-criptografice și generarea de fluxuri de chei, comparând debitul dintre [ihash](https://github.com/anydb-run/api/tree/main/ihash), `Hasher` din biblioteca standard MoonBit și implementarea de referință în Rust.

## Mod de rulare

Rulați benchmark-ul de release sub Native sau Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rulați grupul de control Rust și evaluarea cuprinzătoare cross-target pentru MoonBit:

```bash
bun ./ihash/bench/script/run.js
```

Previzualizați sau generați diagrame SVG comparative și rulați profilarea performanței:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Proiecte evaluate

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: comparația debitului de digest între `@ihash.hash64` și `Hasher` din biblioteca standard pentru diferite lungimi ale datelor de intrare în octeți
- `stream_1m`: debitul generării continue a unui flux de chei pseudoaleatorii de 1 MiB prin `@ihash.Stream::fill`
