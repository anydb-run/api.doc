# blake3/bench

BLAKE3 كرىپتوگرافىيەلىك ھاش ۋە بۆلەكلىك تارماق دەرىخى بىرلەشتۈرۈش ئىقتىدار ئۆلچەش توپلىمى، نىشانلار ئارا ئۆتكۈزۈش مىقدارىنى ئۆلچەپ، رەسمىي Rust `blake3` ۋە `b3_tree` بىلەن سېلىشتۇرۇپ باھالاش.

ئاساسىي كىتابخانا [blake3](https://github.com/anydb-run/api/tree/main/blake3) دا، ئومۇمىي ئۆلچەش قورالى بولسا [bench](https://github.com/anydb-run/api/tree/main/bench) دا.

## ئىجرا قىلىش ئۇسۇلى

Native ياكى Wasm-GC ئاستىدا release ئۆلچەشنى ئىجرا قىلىڭ (JSON كۆرسەتكۈچلىرى چىقىرىلىدۇ):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust سېلىشتۇرۇش گۇرۇپپىسى ۋە MoonBit نىڭ نىشانلار ئارا ئومۇمىي باھالاشىنى ئىجرا قىلىڭ:

```bash
bun ./blake3/bench/script/run.js
```

يەرلىك ئالدىن كۆرۈش ياكى سېلىشتۇرۇش SVG گرافىكىنى ھاسىل قىلىڭ، شۇنداقلا قىزىق نۇقتا ئەۋرىشكە ئېلىش ۋە WAT تەھلىلىنى ئىجرا قىلىڭ:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## باھالاش تۈرلىرى

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: ئوخشاش بولمىغان كىرگۈزۈش كۆلىمىدە `@blake3.hash` نىڭ بىر قېتىملىق خۇلاسىلەش ئۆتكۈزۈش مىقدارى
- `hash_blocks_4m`: `@blake3.hash_blocks` نىڭ چوڭ بۆلەك يۈكىدە بارلىق تارماق بۆلەك ھاشلىرىنى چىقىرىشىغا كېتىدىغان ۋاقىت
- `merge_root`: `@blake3.merge_root` نىڭ تارماق بۆلەك خۇلاسىلىرى ماترىتساسىغا Merkle دەرىخى بىرلەشتۈرۈشىنى ئىجرا قىلىشىغا كېتىدىغان ۋاقىت
