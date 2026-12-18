# blake3/bench

BLAKE3-benchmarkpakke for kryptografisk hashing og samanslåing av deltrær; måler gjennomstrøyming på tvers av mål og samanliknar med offisielle Rust-bibliotek `blake3` og `b3_tree`.

Kjernebiblioteket ligg i [blake3](https://github.com/anydb-run/api/tree/main/blake3), dei generelle benchmarkverktøya finst i [bench](https://github.com/anydb-run/api/tree/main/bench).

## Korleis køyre

Køyre release-benchmarken under Native eller Wasm-GC (skriv ut JSON-måltal):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Køyre Rust-kontrollgruppa og den omfattande tverrmålsutgreiinga for MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Førehandsvis eller generer samanliknande SVG-diagram lokalt, og køyr sampling av varme punkt og WAT-analyse:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Benchmarkpunkt

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: éinseksjons-`@blake3.hash`-gjennomstrøyming ved ulike inndatastorleikar
- `hash_blocks_4m`: tidsbruken til `@blake3.hash_blocks` for å skrive ut alle delblokkhashane på stor blokklast
- `merge_root`: tidsbruken til `@blake3.merge_root` for å utføre Merkle-tre-samanslåing på delblokk-digest-tabellen
