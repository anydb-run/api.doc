# blake3/bench

Pecyn mesur perfformiad BLAKE3 ar gyfer hacio criptograffig a chyfuno is-gloeddi coed, sy'n mesur trwythiant ar draws targedau ac yn cymharu â'r llyfrau swyddogol Rust `blake3` a `b3_tree`.

Mae'r llyfr craidd yn [blake3](https://github.com/anydb-run/api/tree/main/blake3), a'r offeryn mesur cyffredinol yn [bench](https://github.com/anydb-run/api/tree/main/bench).

## Sut i redeg

Rhedeg y mesur ar gyflwr rhyddhau dan Native neu Wasm-GC (gan allbynnu metrigau JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rhedeg y grŵp cymharol Rust a'r mesur cyffredinol ar draws targedau MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Rhagolwg neu gynhyrchu diagramau SVG cymharol yn lleol, yn ogystal â rhedeg samplu pwyntiau poeth a dadansoddiad WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Prosiectau mesur

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: trwythiant un crynodeb o `@blake3.hash` ar draws gwahanol feintiau mewnbwn
- `hash_blocks_4m`: yr amser a gymryd i `@blake3.hash_blocks` allbynnu hacio'r holl is-flociau ar lawdarn fawr
- `merge_root`: yr amser a gymryd i `@blake3.merge_root` gyfuno trefniant crynodebau is-flociau yn goed Merkle
