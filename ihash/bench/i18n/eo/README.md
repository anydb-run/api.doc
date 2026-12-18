# ihash/bench

Nekriptografia altrapideca haŝ- kaj ŝlosilfluogenera bencmarka kompleto, kiu komparas la traktokapablon de [ihash](https://github.com/anydb-run/api/tree/main/ihash) kun la `Hasher` de la norma biblioteko de MoonBit kaj la referenca implemento en Rust.

## Maniero de funkciigo

Funkiigu la release-bencmarkon sub Native aŭ Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Funkiigu la Rustan kontrolgrupon kaj la intercelan ĝeneralan bencmarkadon de MoonBit:

```bash
bun ./ihash/bench/script/run.js
```

Antaŭrigardu aŭ generu komparajn SVG-diagramojn, kaj funkciigu rendimentan profilon:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Bencmarkaj elementoj

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`：Komparo de la resuma traktokapablo inter `@ihash.hash64` kaj la `Hasher` de la norma biblioteko por diversaj longoj de eniga bajtofluo
- `stream_1m`：La traktokapablo de `@ihash.Stream::fill` por senĉese generi 1 MiB da pseŭdohazarda ŝlosilfluo
