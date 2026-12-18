# blake3/bench

Benchmarksuite voor BLAKE3-cryptografische hashing en prestaties bij het samenvoegen van subbomen in blokken; meet de doorvoer over doelen en vergelijkt met de officiële Rust-bibliotheken `blake3` en `b3_tree`.

De kernbibliotheek bevindt zich in [blake3](https://github.com/anydb-run/api/tree/main/blake3); algemene benchmarktools staan in [bench](https://github.com/anydb-run/api/tree/main/bench).

## Uitvoeringswijze

Voer de release-benchmark uit onder Native of Wasm-GC (JSON-metrieken als uitvoer):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Voer de Rust-controlegroep en de volledige cross-target-evaluatie van MoonBit uit:

```bash
bun ./blake3/bench/script/run.js
```

Locaal weergeven of vergelijkende SVG-diagrammen genereren, en hot-spot-sampling en WAT-analyse uitvoeren:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Te evalueren onderdelen

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: doorvoer per enkele digest van `@blake3.hash` bij verschillende invoergroottes
- `hash_blocks_4m`: de uitvoeringstijd van `@blake3.hash_blocks` om alle subblokhashes bij grote blokladingen te genereren
- `merge_root`: de uitvoeringstijd van `@blake3.merge_root` voor het samenvoegen van een Merkle-boom over een array van subblokdigests
