# blake3/bench

BLAKE3 комплет за перформанси на криптографско хеширање и спојување на поддрвја по блокови, со мерење на пропусен опсег меѓу цели и споредбена процена со официјалните Rust `blake3` и `b3_tree`.

Јадрната библиотека е во [blake3](https://github.com/anydb-run/api/tree/main/blake3), а општата алатка за базни тестирања е во [bench](https://github.com/anydb-run/api/tree/main/bench).

## Начин на извршување

Извршете release базни тестирања во Native или Wasm-GC (се испишуваат JSON метрики):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Извршете Rust контролна група и сеопфатна меѓуцелна процена со MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Локален преглед или генерирање на споредбени SVG графици, како и извршување на профилување на хот-спотови и WAT анализа:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Предмети на процена

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: пропусен опсег на еден извод на `@blake3.hash` при различни големини на влезот
- `hash_blocks_4m`: време за `@blake3.hash_blocks` да ги испише сите хешови на подблоковите при големи блок-товари
- `merge_root`: време за `@blake3.merge_root` да изврши Merkle-спојување на низа од хешови на подблоковите
