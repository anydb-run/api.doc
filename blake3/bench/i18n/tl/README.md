# blake3/bench

BLAKE3 cryptographic hash at block-subtree merging performance benchmark suite; sinusukat ang cross-target throughput at ikinukumpara sa opisyal na Rust `blake3` at `b3_tree`.

Ang pangunahing library ay nasa [blake3](https://github.com/anydb-run/api/tree/main/blake3); para sa pangkalahatang benchmark tool, tingnan ang [bench](https://github.com/anydb-run/api/tree/main/bench).

## Paraan ng Pagpapatakbo

Patakbuhin ang release benchmark sa ilalim ng Native o Wasm-GC (maglalabas ng JSON metrics):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Patakbuhin ang Rust control group at ang MoonBit cross-target comprehensive evaluation:

```bash
bun ./blake3/bench/script/run.js
```

Mag-preview nang lokal o bumuo ng comparison SVG chart, at patakbuhin ang hotspot sampling at WAT analysis:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Mga Sinusuring Item

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`：single-digest throughput ng `@blake3.hash` sa iba't ibang laki ng input
- `hash_blocks_4m`：oras ng `@blake3.hash_blocks` na i-output ang lahat ng sub-block hash sa malalaking payload
- `merge_root`：oras ng `@blake3.merge_root` na i-merge ang sub-block digest array gamit ang Merkle tree
