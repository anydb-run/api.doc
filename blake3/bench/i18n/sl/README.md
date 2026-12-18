# blake3/bench

BLAKE3 kriptografski hash in združevanje razdeljenih poddreves – merilni sklop za zmogljivosti; meri pretok med cilji in primerja z uradnima Rustovima knjižnicama `blake3` in `b3_tree`.

Osnovna knjižnica se nahaja v [blake3](https://github.com/anydb-run/api/tree/main/blake3), splošni benchmark orodji pa v [bench](https://github.com/anydb-run/api/tree/main/bench).

## Način zažeganja

Zaženite release benchmark v okolju Native ali Wasm-GC (izpis metrik v JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Zaženite Rustov kontrolni sklop in celovito MoonBIT-ovo medciljno ocenitev:

```bash
bun ./blake3/bench/script/run.js
```

Lokalni predogled ali generiranje primerjalnih SVG grafikonov ter izvedba vzorčenja toplotnih točk in analize WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Postavke ocenjevanja

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: pretok enkratnega povzetka `@blake3.hash` pri različnih velikostih vhodnih podatkov
- `hash_blocks_4m`: čas izpisa vseh podblokovih hashov s funkcijo `@blake3.hash_blocks` na velikem obsegu podatkov
- `merge_root`: čas izvedbe združevanja Merklejevega drevesa nad poljem povzetkov podblokov s funkcijo `@blake3.merge_root`
