# blake3/bench

BLAKE3 kryptografický hashovací benchmarkový balík so zlučovaním podstromov a blokov, merajúci prierezovú priepustnosť medzi cieľmi a porovnávajúci s oficiálnymi Rust knižnicami `blake3` a `b3_tree`.

Jadrovo knižnica sa nachádza v [blake3](https://github.com/anydb-run/api/tree/main/blake3), univerzálny benchmarkový nástroj v [bench](https://github.com/anydb-run/api/tree/main/bench).

## Spustenie

Spustenie release benchmarku v prostredí Native alebo Wasm-GC (výstup metrík v JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Spustenie kontrolnej skupiny v Ruste a komplexného medziplatformového testovania MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Lokálne zobrazenie alebo generovanie porovnávacích SVG grafov, ako aj profilovanie horúcich bodov a analýza WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Testované položky

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: priepustnosť jednorazového výpočtu súhrnu `@blake3.hash` pri rôznych veľkostiach vstupu
- `hash_blocks_4m`: čas potrebný na výpočet všetkých hashov podblokov pomocou `@blake3.hash_blocks` pri veľkých náložkách
- `merge_root`: čas zlučovania pole súhrnov podblokov do Merkleovho stromu pomocou `@blake3.merge_root`
