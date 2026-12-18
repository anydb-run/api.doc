# ihash/bench

Набор эталонных тэстаў для высокахуткаснага некрыптаграфічнага хэшавання і генерацыі ключавых патокаў, які параўноўвае прадукцыйнасць [ihash](https://github.com/anydb-run/api/tree/main/ihash) са стандартнай бібліятэкай MoonBit `Hasher` і эталоннай рэалізацыяй на Rust.

## Спосаб запуску

Запусціце рэлізныя эталонныя тэсты ў Native або Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Запусціце кантрольную групу на Rust і комплексныя эталонныя тэсты MoonBit для розных кампіляцыйных мэт:

```bash
bun ./ihash/bench/script/run.js
```

Прагляньте або згенеравайце параўнальныя SVG-дыяграмы і запусціце профіляванне прадукцыйнасці:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Раздзелы эталонных тэстаў

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: параўнанне прадукцыйнасці генерацыі дайджэстаў `@ihash.hash64` і стандартнай бібліятэкі `Hasher` пры рознай даўжыні ўваходных даных у байтах
- `stream_1m`: прадукцыйнасць бесперапыннай генерацыі 1 MiB псеўдавыпадковага ключавога патока з дапамогай `@ihash.Stream::fill`
