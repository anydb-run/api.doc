# blake3/bench

BLAKE3 пакет за бенчмаркинг перформансе криптографског хеша и спајања подстабара по блоковима, мери пропусност међу циљевима и врши упоређујућу процену са званичним Rust `blake3` и `b3_tree`.

Основна библиотека се налази у [blake3](https://github.com/anydb-run/api/tree/main/blake3), а универзални алати за бенчмаркинг у [bench](https://github.com/anydb-run/api/tree/main/bench).

## Начин покретања

Покрените release бенчмарк у Native или Wasm-GC окружењу (излаз JSON метрике):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Покрените Rust контролну групу и свеобухватну међуциљну процену за MoonBit:

```bash
bun ./blake3/bench/script/run.js
```

Локално прегледајте или генеришите упоредне SVG графиконе, као и покрените профилирање врућих тачака и WAT анализу:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Ставке процене

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: пропусност једног `@blake3.hash` хеша при различитим величинама улаза
- `hash_blocks_4m`: време које `@blake3.hash_blocks` траје да изврши све подблоковске хешеве на великом оптерећењу
- `merge_root`: време које `@blake3.merge_root` траје да изврши спајање Merkle стабла над низом подблоковских хешева
