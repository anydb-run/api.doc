# blake3/bench

BLAKE3-afköstsmælingarsetur fyrir kryptógrafíska hash og sameiningu blokkundirtrjáa, mælir umferð yfir margs konar markkerfi og ber saman við opinberu Rust `blake3` og `b3_tree`.

Kjarnabókasafnið er í [blake3](https://github.com/anydb-run/api/tree/main/blake3), almenna afköstsmælitækið er í [bench](https://github.com/anydb-run/api/tree/main/bench).

## Keyrsluaðferð

Keyrðu release-afköstsmælingu á Native eða Wasm-GC (úttak gefur JSON-mælikvarða):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Keyrðu Rust-bekkjarbót og heildstæða MoonBit-mæling yfir margs konar markkerfi:

```bash
bun ./blake3/bench/script/run.js
```

Forskoðaðu staðla eða búðu til samanburðar-SVG-gróf, og keyrðu hitapunktssöfnun og WAT-greiningu:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Mælikvarðar

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: umferð einrar samantektar `@blake3.hash` við mismunandi inntaksstærðir
- `hash_blocks_4m`: tíminn sem `@blake3.hash_blocks` notar til að útskrifa öll undirblokkahash á stórum gagnabörum
- `merge_root`: tíminn sem `@blake3.merge_root` notar til að sameina undirblokkasamantektir í Merkle-tré
