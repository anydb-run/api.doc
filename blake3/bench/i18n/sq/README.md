# blake3/bench

BLAKE3: paket benchmarkesh për hashet kriptografike dhe bashkimin e nën-pemëve të blloqeve, që mat përftueshmërinë ndërmjet objektivave dhe e krahason me bibliotekat zyrtare të Rust-it `blake3` dhe `b3_tree`.

Biblioteka kryesore ndodhet në [blake3](https://github.com/anydb-run/api/tree/main/blake3), mjetet e përgjithshme të benchmarkut gjenden në [bench](https://github.com/anydb-run/api/tree/main/bench).

## Mënyra e ekzekutimit

Ekzekutojeni benchmarkun e release në Native ose Wasm-GC (prodhon tregues në JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Ekzekutojeni grupin krahasues të Rust-it dhe vlerësimin e përgjithshëm ndërmjet objektivave me MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Shikoni lokalisht ose gjeneroni grafikun krahasues SVG, si dhe ekzekutojeni kampionimin e pikave të nxehta dhe analizën WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Provat e vlerësimit

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: përftueshmëria e një përmbledhjeje të vetme me `@blake3.hash` për madhësi të ndryshme të të dhënave hyrëse
- `hash_blocks_4m`: koha e nevojshme që `@blake3.hash_blocks` përdor për të prodhuar të gjitha hashet e nën-bloqeve mbi një ngarkesë të madhe
- `merge_root`: koha e nevojshme që `@blake3.merge_root` përdor për të kryer bashkimin e pemës Merkle mbi një varg përmbledhjesh të nën-bloqeve
