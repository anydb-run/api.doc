# blake3/bench

BLAKE3 kryptografisen haun ja lohkoalipuiden yhdistelyn suorituskykyvertailusarja, joka mittaa monikohdeläpäisykyvyn ja vertaa sitä virallisiin Rustin `blake3`- ja `b3_tree`-kirjastoihin.

Ydinkirjasto sijaitsee osoitteessa [blake3](https://github.com/anydb-run/api/tree/main/blake3), ja yleinen vertailutyökalu löytyy osoitteesta [bench](https://github.com/anydb-run/api/tree/main/bench).

## Käyttö

Suorita julkaisuversion vertailu Native- tai Wasm-GC-ympäristössä (JSON-mittarit tulostena):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Suorita Rustin vertailuryhmä sekä MoonBitin monikohdekokonaisvertailu:

```bash
bun ./blake3/bench/script/run.js
```

Esikatsele paikallisesti tai luo vertailu-SVG-kaavioita sekä suorita kuumapisteiden näytteenottoa ja WAT-analyysia:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Arviointikohteet

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: `@blake3.hash`-toiminnon yhden tiivisteen läpäisykyky eri syötekokoilla
- `hash_blocks_4m`: `@blake3.hash_blocks`-toiminnon suorittama aika, kun kaikki alilohkojen haubit tuotetaan suuresta kuormasta
- `merge_root`: `@blake3.merge_root`-toiminnon suorittama aika, kun alilohkojen tiivistejono yhdistetään Merkle-puuksi
