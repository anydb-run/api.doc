# blake3/bench

BLAKE3: набор для бенчмаркінгу прадукцыйнасці крыптаграфічнага хэшавання і аб'яднання паддрэваў па блоках, які вымярае прасоўванне паміж рознымі мэтавымі платформамі і параўноўвае яго з афіцыйнымі Rust `blake3` і `b3_tree`.

Асноўная бібліятэка размяшчана ў [blake3](https://github.com/anydb-run/api/tree/main/blake3), агульны інструмент для бенчмаркінгу — у [bench](https://github.com/anydb-run/api/tree/main/bench).

## Спосаб запуску

Запуск release-бенчмарку ў Native або Wasm-GC (вывад паказчыкаў у JSON):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Запуск кантрольнай групы на Rust і комплекснага крос-платформавага тэставання MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Лакальнае прасоўванне або генерацыя параўнальных SVG-дыяграм, а таксама запуск прафільравання гарачых участкаў і аналізу WAT:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Паказчыкі даследавання

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: прадукцыйнасць аднаразовага вылічэння хэша праз `@blake3.hash` для розных памераў уваходных даных
- `hash_blocks_4m`: час вылічэння ўсіх хэшаў падблокаў праз `@blake3.hash_blocks` на вялікім аб'ёме даных
- `merge_root`: час выканання Merkle-аб'яднання масіву хэшаў падблокаў праз `@blake3.merge_root`
