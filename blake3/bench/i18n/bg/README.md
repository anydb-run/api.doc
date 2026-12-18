# blake3/bench

BLAKE3 — набор от бенчмарки за криптографско хеширане и обединяване на поддървета по блокове, измерващ пропускателната способност между цели и сравняващ резултатите с официалните Rust `blake3` и `b3_tree`.

Основната библиотека се намира в [blake3](https://github.com/anydb-run/api/tree/main/blake3), а универсалният инструмент за бенчмаркиране — в [bench](https://github.com/anydb-run/api/tree/main/bench).

## Начин на изпълнение

Изпълнете release бенчмарка в Native или Wasm-GC (резултатите се извеждат като JSON показатели):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Изпълнете контролната група в Rust и комплексното сравнително тестване между цели в MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Прегледете локално или генерирайте сравнителна SVG диаграма, както и изпълнете профилиране на горещите точки и анализ на WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Тествани показатели

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: пропускателна способност на едноично изчисляване на хеш чрез `@blake3.hash` при различни размери на входните данни
- `hash_blocks_4m`: времето, необходимо на `@blake3.hash_blocks` да изчисли хешовете на всички подблокове при обработка на голям блок данни
- `merge_root`: времето, необходимо на `@blake3.merge_root` да извърши обединяване по Меркъл-дърво на масив от хешове на подблокове
