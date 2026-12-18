# blake3/bench

Suite bhainisteachta feidhmíochta BLAKE3 do chript-shnáithithe agus do chomhcheangal crann fo-chodanna, a thomhaiseann trastonnachas idir spriocanna agus a dhéanann comparáid leis an gcláirlib oifigiúil Rust `blake3` agus `b3_tree`.

Tá an príomhleabharlann le fáil in [blake3](https://github.com/anydb-run/api/tree/main/blake3), agus tá an uirlis ghinearálta tástála le fáil in [bench](https://github.com/anydb-run/api/tree/main/bench).

## Conas é a rith

Rith an tástáil le haghaidh leagan release faoi Native nó Wasm-GC (táirgeann sé méadrachtaí JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rith an grúpa comhfhreagrach Rust agus an tástáil iomlán idirsprioc MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Réamhamharc áitiúil nó táibléid SVG comparáide a ghiniúint, chomh maith le sampláil phointí teasa agus anailís WAT a rith:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Táscairí tástála

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: trastonnachas aon-toraidh `@blake3.hash` ag scálaí ionchuir éagsúla
- `hash_blocks_4m`: an t-am a thógann sé ar `@blake3.hash_blocks` snaidhmeanna fo-chodanna uile a tháirgeadh ar phéisteanna móra
- `merge_root`: an t-am a thógann sé ar `@blake3.merge_root` crann Merkle a chomhcheangal ó sheichimh snaidhmeanna fo-chodanna
