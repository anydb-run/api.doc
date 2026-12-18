# ihash/bench

Бенчмарк комплект за високоскоростни некриптографски хешове и генериране на ключови потоци; сравнява пропускателната способност на [ihash](https://github.com/anydb-run/api/tree/main/ihash) със стандартната библиотека `Hasher` на MoonBit и референтната реализация на Rust.

## Начин на изпълнение

Изпълнете release бенчмарка в среда Native или Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Изпълнете контролната група на Rust и комплексното междуцелево оценяване на MoonBit:

```bash
bun ./ihash/bench/script/run.js
```

Прегледайте или генерирайте сравнителна SVG диаграма, както и изпълнете профилиране на производителността:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Обекти на оценка

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: сравнение на пропускателната способност при генериране на хеш-дайджести между `@ihash.hash64` и стандартната библиотека `Hasher` при различни дължини на входните байтове
- `stream_1m`: пропускателна способност при непрекъснато генериране на псевдослучаен ключов поток от 1 MiB чрез `@ihash.Stream::fill`
