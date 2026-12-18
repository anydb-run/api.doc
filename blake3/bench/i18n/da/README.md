# blake3/bench

BLAKE3-kryptografisk hash- og benchmarkpakke til ydeevne ved deltræ-sammenføjning og blokdivision, der måler gennemstrømning på tværs af mål og sammenligner med de officielle Rust-biblioteker `blake3` og `b3_tree`.

Kernebiblioteket findes i [blake3](https://github.com/anydb-run/api/tree/main/blake3), mens det generelle benchmarkværktøj findes i [bench](https://github.com/anydb-run/api/tree/main/bench).

## Sådan køres det

Kør release-benchmarken under Native eller Wasm-GC (output som JSON-målinger):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Kør Rust-kontrolgruppen og den omfattende tværmåls-evaluering for MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Vis en lokal forhåndsvisning eller generer sammenligningsdiagrammer i SVG, samt kør hotspot-sampling og WAT-analyse:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Benchmarkpunkter

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: gennemstrømning pr. enkelt hash-opslag med `@blake3.hash` ved forskellige inputstørrelser
- `hash_blocks_4m`: tid til at `@blake3.hash_blocks` udskriver hashes for alle delblokke ved behandling af store datamængder
- `merge_root`: tid til at `@blake3.merge_root` udfører en Merkle-træ-sammenføjning af et array med delblokkens hashes
