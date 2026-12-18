# blake3/bench

Маҷмӯи санҷишии муқоисавии самаранокии хеш-хешкунии криптографии BLAKE3 ва муттаҳидсозии зердарахтҳои блокӣ, ки гузаронандагии байни ҳадафҳоро чен карда, онро бо китобхонаҳои расмии Rust — `blake3` ва `b3_tree` муқоиса мекунад.

Китобхонаи асосӣ дар [blake3](https://github.com/anydb-run/api/tree/main/blake3) ҷойгир аст; абзори умумии санҷиширо дар [bench](https://github.com/anydb-run/api/tree/main/bench) бинед.

## Тарзи иҷро

Дар муҳити Native ё Wasm-GC санҷиши версияи release-ро иҷро кунед (нишондиҳандаҳо ба шакли JSON бароварда мешаванд):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Гурӯҳи муқоисавии Rust ва арзёбии ҳамаҷонибаи MoonBit-ро дар байни ҳадафҳои гуногун иҷро кунед:

```bash
bun ./blake3/bench/script/run.js
```

Дар маҳалл пешнамоиш ё тавлиди диаграммаҳои муқоисавии SVG-ро анҷом диҳед, инчунин намунагирии нуқтаҳои сербор ва таҳлили WAT-ро иҷро кунед:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Мавридҳои арзёбӣ

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: гузаронандагии як маротиба ҳосилкунии хеш бо `@blake3.hash` дар миқёсҳои гуногуни вурудӣ
- `hash_blocks_4m`: вақти сарфшудаи `@blake3.hash_blocks` барои баровардани хеш-хешкунии ҳамаи блокҳои зерӣ дар борҳои калон
- `merge_root`: вақти сарфшудаи `@blake3.merge_root` барои иҷрои муттаҳидсозии дарахти Merkle рӯйи массиви хеш-хешкуниҳои блокҳои зерӣ
