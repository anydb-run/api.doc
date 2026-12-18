# ihash/bench

Suite de referència per a hash ràpids no criptogràfics i generació de fluxos de claus, que compara el rendiment de [ihash](https://github.com/anydb-run/api/tree/main/ihash) amb el `Hasher` de la biblioteca estàndard de MoonBit i la implementació de referència en Rust.

## Com executar-lo

Executeu el benchmark de versió de publicació en entorn Native o Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Executeu el grup de control en Rust i la comparativa integral entre plataformes de MoonBit:

```bash
bun ./ihash/bench/script/run.js
```

Visualitzeu o genereu els gràfics SVG comparatius, així com executeu l'anàlisi de rendiment:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Proves incloses

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: comparativa del rendiment de resum de `@ihash.hash64` i del `Hasher` de la biblioteca estàndard per a diferents longituds d'entrada en bytes
- `stream_1m`: rendiment de `@ihash.Stream::fill` en generar contínuament 1 MiB de flux de claus pseudoaleatòries
