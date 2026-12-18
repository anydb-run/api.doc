# ihash/bench

Mittenkrüptograafiline kiirhašimise ja võtmevoo genereerimise võrdluskatsete komplekt, mis võrdleb [ihash](https://github.com/anydb-run/api/tree/main/ihash) läbilaskevõimet MoonBiti standardraamatukogu `Hasher` ja Rusti referentsrakendusega.

## Käivitamine

Käivitage väljalaskeversiooni võrdluskatseid Native või Wasm-GC platvormil:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Käivitage Rusti kontrollrühma ja MoonBiti sihtplatvormidevaheline üldine võrdluskatse:

```bash
bun ./ihash/bench/script/run.js
```

Vaadake eelvaates või genereerige võrdlevad SVG-diagrammid ning käivitage jõudlusanalüüs:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Võrdluskatsete üksused

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: erineva sisendi pikkuse korral `@ihash.hash64` ja standardraamatukogu `Hasher` hašisummade läbilaskevõime võrdlus
- `stream_1m`: `@ihash.Stream::fill` läbilaskevõime 1 MiB suuruse pseudojuhusliku võtmevoo pideva genereerimisel
