# blake3/bench

Набір для бенчмаркінгу продуктивності криптографічного хешування BLAKE3 та об'єднання піддерев із блокуванням, що вимірює пропускну здатність між цілями та порівнює результати з офіційними Rust-бібліотеками `blake3` і `b3_tree`.

Основна бібліотека розташована за адресою [blake3](https://github.com/anydb-run/api/tree/main/blake3), а універсальний інструмент для бенчмаркінгу — за адресою [bench](https://github.com/anydb-run/api/tree/main/bench).

## Спосіб запуску

Запустіть бенчмарк у режимі release в середовищі Native або Wasm-GC (виводить метрики у форматі JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Запустіть контрольну групу на Rust та комплексне міжцільове тестування MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Перегляньте локально або згенеруйте порівняльну SVG-діаграму, а також запустіть вибірку гарячих точок та аналіз WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Параметри тестування

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: пропускна здатність одноразового обчислення хешу за допомогою `@blake3.hash` для різних розмірів вхідних даних
- `hash_blocks_4m`: час, необхідний `@blake3.hash_blocks` для виведення хешів усіх підблоків на великому обсязі даних
- `merge_root`: час, необхідний `@blake3.merge_root` для об'єднання за деревом Меркла масиву хешів підблоків
