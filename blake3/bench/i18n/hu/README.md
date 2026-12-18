# blake3/bench

BLAKE3 kriptográfiai hashelési és blokkos altfa-olvasztási teljesítmény-tesztkészlet, amely a célpontok közötti átviteli sebességet méri, és összehasonlítja a hivatalos Rust `blake3` valamint `b3_tree` implementációval.

A magkönyvtár a [blake3](https://github.com/anydb-run/api/tree/main/blake3) úton érhető el, az általános teszteszközöket a [bench](https://github.com/anydb-run/api/tree/main/bench) könyvtárban találja.

## Használat

Release teszt futtatása Native vagy Wasm-GC környezetben (JSON-mutatók kimenete):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

A Rust-összehasonlító csoport és a MoonBit célpontokon átívelő átfogó értékelés futtatása:

```bash
bun ./blake3/bench/script/run.js
```

Helyi előnézet vagy az összehasonlító SVG-diagram generálása, valamint a forró pontok mintavétele és a WAT-elemzés futtatása:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Értékelt tesztek

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: a `@blake3.hash` egyszeri összefoglaló átviteli sebessége különböző bemeneti méretek mellett
- `hash_blocks_4m`: a `@blake3.hash_blocks` nagy terhelésű adatmellékleten végrehajtott teljes alblokk-hash-kimeneteléséhez szükséges idő
- `merge_root`: a `@blake3.merge_root` alblokk-összefoglaló tömbön végzett Merkle-fa-olvasztáshoz szükséges idő
