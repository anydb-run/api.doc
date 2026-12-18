# ihash/bench

Benchmark-sæt til højhastigheds-hashing uden kryptografi og nøglestrømsgenerering, der sammenligner [ihash](https://github.com/anydb-run/api/tree/main/ihash) med MoonBits standardbiblioteks `Hasher` og Rusts referenceimplementering mht. gennemstrømning.

## Sådan køres det

Kør release-benchmarken under Native eller Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Kør Rust-kontrolgruppen og MoonBits tværmålsomfattende evaluering:

```bash
bun ./ihash/bench/script/run.js
```

Se forud eller generer sammenligningsdiagrammer i SVG samt kør ydeevneprofilering:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Evalueringspunkter

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: Sammenligning af hash-gennemstrømning mellem `@ihash.hash64` og standardbibliotekets `Hasher` ved forskellige inputlængder i bytes
- `stream_1m`: Gennemstrømning ved kontinuerlig generering af 1 MiB pseudotilfældig nøglestrøm med `@ihash.Stream::fill`
