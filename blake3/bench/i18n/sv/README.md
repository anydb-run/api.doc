# blake3/bench

BLAKE3-kryptografisk hash- och blockträdssammanslagning, prestandabenchsvit som mäter genomströmning över olika mål och jämför med den officiella Rust-biblioteken `blake3` och `b3_tree`.

Kärnbiblioteket finns i [blake3](https://github.com/anydb-run/api/tree/main/blake3), och det allmänna benchmark-verktyget finns i [bench](https://github.com/anydb-run/api/tree/main/bench).

## Körning

Kör release-benchmarks under Native eller Wasm-GC (matrar JSON-matriser):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Kör Rust-kontrollgrupp och MoonBit-övergripande test över olika mål:

```bash
bun ./blake3/bench/script/run.js
```

Förhandsgranska eller generera jämförande SVG-diagram lokalt, samt kör hotspotprofilering och WAT-analys:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Testobjekt

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: genomströmning för en enskild hashning med `@blake3.hash` vid olika indatamängder
- `hash_blocks_4m`: tid som `@blake3.hash_blocks` tar för att producera alla delblockshashar från en stor datamängd
- `merge_root`: tid som `@blake3.merge_root` tar för att utföra en Merkle-trädssammanslagning på en array med delblockshashar
