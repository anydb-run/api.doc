# blake3/bench

Suite tomhas-labhaird coileanta BLAKE3 airson criopta-shuathadh agus co-aonadh crann fo-ghreim, a' tomhas trafaig thar amasan agus ga choimeas ris na h-oifigeil Rust `blake3` agus `b3_tree`.

Tha am prìomh leabharlann aig [blake3](https://github.com/anydb-run/api/tree/main/blake3), agus chìthear an inneal tomhais coitcheann aig [bench](https://github.com/anydb-run/api/tree/main/bench).

## Dòigh obrachaidh

Ruirig an tomhas release fo Native no Wasm-GC (a' toirt a-mach tomhasan JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Ruirig an t-sreath Rust airson coimeas agus an deuchainn iomlan thar amasan aig MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Ro-shealladh no cruthaich grafaichean SVG coimeasail gu h-ionadail, agus ruirig samplachadh puingean-teine agus anailis WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Pròiseactan an deuchainn

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: trafaig aon-ghreim `@blake3.hash` fo sgèilean inntrigidh eadar-dhealaichte
- `hash_blocks_4m`: an ùine a bheir e do `@blake3.hash_blocks` suathaidhean nam fo-ghreim uile a thoirt a-mach air luchdan mòra
- `merge_root`: an ùine a bheir e do `@blake3.merge_root` co-aonadh crann Merkle a dhèanamh air sreath de shuathaidhean fo-ghreim
