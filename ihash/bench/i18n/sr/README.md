# ihash/bench

Скуп бенчмаркинг тестова за брзо некриптографско хашење и генерисање клучних токова, који пореди пропусност [ihash](https://github.com/anydb-run/api/tree/main/ihash) са `Hasher` из стандардне библиотеке MoonBit и референтном Rust имплементацијом.

## Начин покретања

Покрените release бенчмарке у Native или Wasm-GC окружењу:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Покрените Rust контролну групу и свеобухватну крос-таргет процену MoonBit-а:

```bash
bun ./ihash/bench/script/run.js
```

Прикажите или генеришите SVG графикон поређења, те покрените профил перформанси:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Предмети процене

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: поређење пропусности резимирања `@ihash.hash64` и `Hasher` из стандардне библиотеке за различите дужине улаза у бајтовима
- `stream_1m`: пропусност непрекидног генерисања псеудослучајног клучног тока од 1 MiB помоћу `@ihash.Stream::fill`
