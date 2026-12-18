# blake3/bench

BLAKE3-kriptografiese hasj- en blokbome-mergingsprestasiebenchmarkpakket wat deurslaaggheid oor teikens meet en met die amptelike Rust `blake3` en `b3_tree` vergelyk.

Die kernbiblioteek is by [blake3](https://github.com/anydb-run/api/tree/main/blake3), en die algemene benchmarkwerktuie is by [bench](https://github.com/anydb-run/api/tree/main/bench).

## Bedieningsmetode

Voer die release-benchmark onder Native of Wasm-GC uit (voer JSON-maatstawwe uit):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Voer die Rust-kontrogroep en die MoonBit-omvattende oorteikenvergelyking uit:

```bash
bun ./blake3/bench/script/run.js
```

Voorskou of genereer plaaslik vergelykende SVG-grafieke, en voer hotspot-staalsnames en WAT-analise uit:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Benchmarkprojekte

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: deurslaaggheid van `@blake3.hash` per opsomming by verskillende invoergroottes
- `hash_blocks_4m`: tyd wat `@blake3.hash_blocks` neem om alle subblokhasse vir groot bloklaaie uit te voer
- `merge_root`: tyd wat `@blake3.merge_root` neem om 'n Merkle-boommerging op 'n array van subblokopsommings uit te voer
