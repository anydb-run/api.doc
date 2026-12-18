# blake3/bench

Набор бенчмарков производительности криптографического хеширования BLAKE3 и слияния поддеревьев с разбивкой на блоки; измеряет межцелевую пропускную способность и сравнивает результаты с официальными Rust `blake3` и `b3_tree`.

Основная библиотека находится по адресу [blake3](https://github.com/anydb-run/api/tree/main/blake3), универсальный инструмент для бенчмарков — [bench](https://github.com/anydb-run/api/tree/main/bench).

## Как запустить

Запустите релизный бенчмарк в среде Native или Wasm-GC (выводятся метрики в формате JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Запустите контрольную группу на Rust и комплексную межцелевую оценку MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Просмотрите локально или сгенерируйте сравнительную SVG-диаграмму, а также выполните профилирование горячих участков и анализ WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Параметры оценки

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: пропускная способность однократного вычисления дайджеста с помощью `@blake3.hash` при различных размерах входных данных
- `hash_blocks_4m`: время, затрачиваемое `@blake3.hash_blocks` на вывод хэшей всех подблоков при обработке больших объёмов данных
- `merge_root`: время, затрачиваемое `@blake3.merge_root` на выполнение слияния массива дайджестов подблоков в дерево Меркла
