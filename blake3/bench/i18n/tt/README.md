# blake3/bench

BLAKE3 криптографик хэшлау һәм блокланган асагачларны берләштерү җитештерүчәнлеген үлчәү комплексы: максат платформалары арасындагы үткәрүчәнлекне үлчи һәм Rust өчен рәсми `blake3` белән `b3_tree` китапханәләренә чагыштыра.

Төп китапхана [blake3](https://github.com/anydb-run/api/tree/main/blake3) катлавында урнашкан, универсаль чагыштыру коралларын [bench](https://github.com/anydb-run/api/tree/main/bench) катлавында табып була.

## Эшләтү ысуллары

Native яки Wasm-GC мохирендә release режимында чагыштыруны эшләтегез (JSON күрсәткечләрен чыгара):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust контрол төркеме һәм MoonBit максатлар арасындагы комплекс чагыштыруны эшләтегез:

```bash
bun ./blake3/bench/script/run.js
```

Җирле карау яки чагыштыру SVG диаграммасын төзү, шулай ук актив нокталарны үрнәк белән өлчәү һәм WAT анализын эшләтү:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Чагыштыру юллары

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: төрле кертем зурлыкларында `@blake3.hash` аша бер хэш төзүнең үткәрүчәнлеге
- `hash_blocks_4m`: `@blake3.hash_blocks` аша зур блок йөкләмәсендә барлык асблок хэшларын чыгару өчен киткән вакыт
- `merge_root`: `@blake3.merge_root` аша асблок хэш массивын Меркл агачы буенча берләштерү өчен киткән вакыт
