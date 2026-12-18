# ihash/bench

Сет за споредбени тестови за високобрзинско некриптографско хеширање и генерирање клучен тек, споредувајќи ја проточноста на [ihash](https://github.com/anydb-run/api/tree/main/ihash) со `Hasher` од стандардната библиотека на MoonBit и со референтната имплементација во Rust.

## Начин на извршување

Извршете го release тестот во Native или Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Извршете ја контролната група во Rust и сеопфатната меѓуцелна споредба на MoonBit:

```bash
bun ./ihash/bench/script/run.js
```

Прегледајте или генерирајте споредбени SVG-графици, како и извршете профил на перформансите:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Предмети на процена

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: споредба на проточноста на дигестот меѓу `@ihash.hash64` и стандардниот `Hasher` при различни должини на влезни бајти
- `stream_1m`: проточност при непрекинато генерирање 1 MiB псевдослучаен клучен тек со `@ihash.Stream::fill`
