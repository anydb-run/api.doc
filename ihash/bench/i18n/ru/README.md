# ihash/bench

Бенчмарк-набор некриптографического высокоскоростного хэширования и генерации ключевых потоков: сравнение пропускной способности [ihash](https://github.com/anydb-run/api/tree/main/ihash) со стандартной библиотекой MoonBit `Hasher` и эталонной реализацией на Rust.

## Способ запуска

Запустите релизный бенчмарк в режиме Native или Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Запустите контрольную группу на Rust и комплексное сравнение MoonBit для разных целевых платформ:

```bash
bun ./ihash/bench/script/run.js
```

Предпросмотр или генерация сравнительных SVG-диаграмм, а также запуск профилирования производительности:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Тестовые показатели

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: сравнение пропускной способности вычисления хэша `@ihash.hash64` и стандартной библиотеки `Hasher` при разной длине входных данных в байтах
- `stream_1m`: пропускная способность непрерывной генерации 1 МиБ псевдослучайного ключевого потока методом `@ihash.Stream::fill`
