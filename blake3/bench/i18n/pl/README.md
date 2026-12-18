# blake3/bench

Zestaw benchmarków wydajności kryptograficznego haszowania BLAKE3 i scalania poddrzew blokowych; mierzy przepustowość między celami oraz porównuje z oficjalnymi bibliotekami Rust `blake3` i `b3_tree`.

Główna biblioteka znajduje się w [blake3](https://github.com/anydb-run/api/tree/main/blake3), a uniwersalne narzędzie do benchmarków w [bench](https://github.com/anydb-run/api/tree/main/bench).

## Sposób uruchamiania

Uruchom benchmark w trybie release w środowisku Native lub Wasm-GC (wyniki w formacie JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Uruchom testy porównawcze z Rust oraz kompleksowe testy międzyplatformowe dla MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Podgląd lokalny lub generowanie porównawczych wykresów SVG, a także uruchomienie próbkowania gorących punktów i analizy WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Testowane przypadki

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: przepustowość pojedynczego skrótu `@blake3.hash` dla różnych rozmiarów danych wejściowych
- `hash_blocks_4m`: czas wygenerowania wszystkich skrótów podbloków przez `@blake3.hash_blocks` przy dużym ładunku danych
- `merge_root`: czas wykonania scalania Merkle'a dla tablicy skrótów podbloków przez `@blake3.merge_root`
