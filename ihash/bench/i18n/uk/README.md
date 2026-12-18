# ihash/bench

Некриптографічний високошвидкісний комплекс бенчмарків хешування та генерації ключових потоків, що порівнює пропускну здатність [ihash](https://github.com/anydb-run/api/tree/main/ihash) зі стандартною бібліотекою MoonBit `Hasher` і референсною реалізацією на Rust.

## Спосіб запуску

Запустіть релізні бенчмарки в середовищі Native або Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Запустіть контрольну групу на Rust та комплексне порівняльне оцінювання MoonBit для різних цільових платформ:

```bash
bun ./ihash/bench/script/run.js
```

Перегляньте або згенеруйте порівняльні SVG-діаграми та запустіть профілювання продуктивності:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Параметри тестування

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: порівняння пропускної здатності генерації хеш-дайджестів `@ihash.hash64` і стандартної бібліотеки `Hasher` за різних довжин вхідних даних у байтах
- `stream_1m`: пропускна здатність безперервної генерації 1 MiB псевдовипадкового ключового потоку за допомогою `@ihash.Stream::fill`
