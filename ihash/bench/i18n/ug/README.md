# ihash/bench

شېفىرلەش بولمىغان يۇقىرى سۈرئەتلىك خاش ۋە ئاچقۇچ ئېقىمى ھاسىل قىلىش ئۆلچەملىك توپلىمى؛ [ihash](https://github.com/anydb-run/api/tree/main/ihash) نى MoonBit ئۆلچەملىك كۇتۇپخانىسىدىكى `Hasher` ۋە Rust نىڭ پايدىلىنىش ئەمەلىيلىتىشى بىلەن سېلىشتۇرۇپ ئۆتكۈزۈش مىقدارىنى سىنايدۇ.

## ئىجرا قىلىش ئۇسۇلى

Native ياكى Wasm-GC مۇھىتىدا release ھالەتتىكى ئۆلچەم سىنىقىنى ئىجرا قىلىڭ：

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rust كونترول گۇرۇپپىسى ۋە MoonBit نىڭ نىشانلار ئارا ئومۇمىي باھالاش سىنىقىنى ئىجرا قىلىڭ：

```bash
bun ./ihash/bench/script/run.js
```

سېلىشتۇرۇش SVG دىئاگراممىسىنى ئالدىن كۆرۈڭ ياكى ھاسىل قىلىڭ، شۇنداقلا ئىقتىدار تەھلىلىنى ئىجرا قىلىڭ：

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## باھالاش تۈرلىرى

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`：كىرگۈزۈلمە بايت ئۇزۇنلۇقى ئوخشاش بولمىغان ئەھۋاللاردا `@ihash.hash64` بىلەن ئۆلچەملىك كۇتۇپخانىدىكى `Hasher` نىڭ خۇلاسىلەش ئۆتكۈزۈش مىقدارىنى سېلىشتۇرۇش
- `stream_1m`：`@ihash.Stream::fill` ئارقىلىق ئۇدا 1 MiB ساختا تاسادىپىي ئاچقۇچ ئېقىمى ھاسىل قىلىش ئۆتكۈزۈش مىقدارى
