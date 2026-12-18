# blake3/bench

کیتێکی بنچمارکی کارای هاشکردنی کریپتۆگرافی و یەکخستنی دارە لاوەکییە بلۆکییەکانی BLAKE3، کە توانای گواستنەوەی داتای نێوان ئامانجە جیاوازەکان پێوانە دەکات و بەراوردی بە وەشانە فەرمییەکانی Rustی `blake3` و `b3_tree` دەکات.

کتێبخانەی سەرەکی لە [blake3](https://github.com/anydb-run/api/tree/main/blake3) هەڵکەوتووە، ئامرازی گشتیی بنچمارکیش لە [bench](https://github.com/anydb-run/api/tree/main/bench) دەبینرێت.

## شێوازی کارپێکردن

لە ژێر Native یان Wasm-GC بنچمارکی release بەڕێوە ببە (پێوەرەکان بە شێوەی JSON دەردەچن)：

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

گرووپی بەراوردی Rust و هەڵسەنگاندنی گشتگیری نێوان‌ئامانجی MoonBit بەڕێوە ببە：

```bash
bun ./blake3/bench/script/run.js
```

پێشبینینێکی ناوخۆیی بکە یان هێڵکاری SVGی بەراوردی دروست بکە، هەروەها نموونەگرتنی خاڵە گەرمەکان و شیکاری WAT بەڕێوە ببە：

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## بابەتەکانی هەڵسەنگاندن

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`：توانای گواستنەوەی داتای هەر جارەکی هاشی `@blake3.hash` لە پێوانە جیاوازەکانی هەڵبژاردندا
- `hash_blocks_4m`：کاتی پێویست بۆ `@blake3.hash_blocks` بۆ دەرچوونی هاشی هەموو بلۆکە لاوەکییەکان لەسەر بارێکی گەورە
- `merge_root`：کاتی پێویست بۆ `@blake3.merge_root` بۆ یەکخستنی ئارایەی هاشە لاوەکییەکان بە پێی داری Merkle
