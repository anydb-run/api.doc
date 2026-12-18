# blake3/bench

BLAKE3 kriptografinio maišymo ir blokų submedžių sujungimo našumo testavimo komplektas, matuojantis tarpinių tikslų protekantį srautą ir palyginantis su oficialiu Rust `blake3` bei `b3_tree`.

Pagrindinė biblioteka – [blake3](https://github.com/anydb-run/api/tree/main/blake3), o universalūs testavimo įrankiai – [bench](https://github.com/anydb-run/api/tree/main/bench).

## Paleidimas

Paleiskite išleidimo versijos testavimą Native arba Wasm-GC aplinkoje (išvestis – JSON rodikliai):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Paleiskite Rust kontrolinę grupę ir visapusišką MoonBit tarpinių tikslų testavimą:

```bash
bun ./blake3/bench/script/run.js
```

Vietoje peržiūrėkite arba sugeneruokite palyginamąjį SVG diagramą bei paleiskite karštųjų taškų ėminių rinkimą ir WAT analizę:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Testavimo sritys

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: skirtingais įvesties dydžiais apskaičiuojant `@blake3.hash` vienkartinės suvestinės protekantį srautą
- `hash_blocks_4m`: laikas, per kurį `@blake3.hash_blocks` apdoroja didelės apkrovos blokus ir sugeneruoja visų subblokų maišas
- `merge_root`: laikas, per kurį `@blake3.merge_root` atlieka Merkle medžio sujungimą su subblokų suvestinių masyvu
