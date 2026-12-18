# blake3/bench

BLAKE3 kriptografia hakaĵa kaj fragmentsubarba kunfanda rendimentbaza testaro, mezuranta transcelan trafluon kaj kompare mezuranta ĝin kun la oficialaj Rustaj `blake3` kaj `b3_tree`.

La ĉefa biblioteko troviĝas ĉe [blake3](https://github.com/anydb-run/api/tree/main/blake3), kaj la ĝenerala baztestilo troviĝas ĉe [bench](https://github.com/anydb-run/api/tree/main/bench).

## Maniero funkciigi

Funkciigu la release-baztestadon sub Native aŭ Wasm-GC (eldonante JSON-indikilojn):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Funkciigu la Rustan kontrolgrupon kaj la MoonBit-an transcelan komparan mezuradon:

```bash
bun ./blake3/bench/script/run.js
```

Loĝe antaŭrigardu aŭ generu komparan SVG-grafikon, kaj funkciigu pintlokan specadon kaj WAT-analizon:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Mezurataj projektoj

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: unufoja resuma trafluo de `@blake3.hash` por diversaj enigaĵaj grandecoj
- `hash_blocks_4m`: daŭro de `@blake3.hash_blocks` por eldoni ĉiujn subblokajn hakaĵojn de granda ŝarĝo
- `merge_root`: daŭro de `@blake3.merge_root` por Merkle-arba kunfando de subblokaj resumaĵoj
