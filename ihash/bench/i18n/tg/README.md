# ihash/bench

Маҷмӯи меъёриҳои хешакидии баландсуръати ғайрикриптографӣ ва тавлиди ҷараёни калид, самаранокии гузаронидани [ihash](https://github.com/anydb-run/api/tree/main/ihash)-ро бо `Hasher`-и китобхонаи стандартии MoonBit ва иҷрои намунавии Rust муқоиса мекунад.

## Тарзи иҷро

Иҷрои меъёри release дар муҳити Native ё Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Иҷрои гурӯҳи назоратии Rust ва арзёбии ҳамаҷонибаи MoonBit дар байни ҳадафҳои гуногун:

```bash
bun ./ihash/bench/script/run.js
```

Пешнамоиш ё тавлиди диаграммаи SVG-и муқоисавӣ ва иҷрои таҳлили иҷро:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Мавзӯъҳои санҷиш

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: муқоисаи самаранокии гузаронидани хешакидҳо байни `@ihash.hash64` ва `Hasher`-и китобхонаи стандартӣ дар дарозии байтҳои вуруди гуногун
- `stream_1m`: самаранокии гузаронидани `@ihash.Stream::fill` ҳангоми тавлиди пайдарпаии 1 MiB ҷараёни калиди псевдотасодуфӣ
