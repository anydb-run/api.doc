# blake3/bench

BLAKE3-kryptografisk hash og blokksubtre-sammenføyings-benchmark-pakke som måler tværmålt gjennomstrømning og sammenligner mot de offisielle Rust-bibliotekene `blake3` og `b3_tree`.

Kjernetbiblioteket ligger i [blake3](https://github.com/anydb-run/api/tree/main/blake3), og generelle benchmarkverktøy finnes i [bench](https://github.com/anydb-run/api/tree/main/bench).

## Kjøremåte

Kjør release-benchmarken i Native eller Wasm-GC (gir ut JSON-målinger):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Kjør Rust-kontrollgruppen og MoonBits omfattende tværmåltevaluering:

```bash
bun ./blake3/bench/script/run.js
```

Forhåndsvis eller generer sammenlignings-SVG-diagrammer lokalt, samt kjør sampling av flaskehalsområder og WAT-analyse:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Evalueringspunkter

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: engangsgjennomstrømning for `@blake3.hash` ved ulike innstørrelser
- `hash_blocks_4m`: tid brukt på å skrive ut alle subblokkhashene for `@blake3.hash_blocks` ved store blokkbelastninger
- `merge_root`: tid brukt på å utføre Merkle-tresammenføyning på tabellen av subblokkhasher for `@blake3.merge_root`
