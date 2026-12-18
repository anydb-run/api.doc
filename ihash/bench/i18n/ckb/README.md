# ihash/bench

کۆمەڵەی بنەڕەتی هەڵسەنگاندنی خێرای هاشکردنی ناکریپتۆگرافیک و دروستکردنی ڕەوتی کلیلەکان، کە [ihash](https://github.com/anydb-run/api/tree/main/ihash) و `Hasher`ی کتێبخانەی ستانداردی MoonBit و جێبەجێکردنی سەرچاوەی Rust لە ڕووی بەرهەمهێنانەوە بەراورد دەکات.

## شێوازی کارپێکردن

لە Native یان Wasm-GC، بنەڕەتی release کارپێ بکە:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

گرووپی بەراوردی Rust و هەڵسەنگاندنی گشتگیری نێوان-ئامانجەکانی MoonBit کارپێ بکە:

```bash
bun ./ihash/bench/script/run.js
```

پێشبینین یان دروستکردنی هێڵکاری SVGی بەراورد، هەروەها کارپێکردنی شیکاریی کارایی:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## بابەتەکانی هەڵسەنگاندن

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`：بەراوردی بەرهەمهێنانی هاشی `@ihash.hash64` و `Hasher`ی کتێبخانەی ستاندارد لە درێژاییە جیاوازەکانی بایتی هاتوودا
- `stream_1m`：بەرهەمهێنانی ڕەوتی 1 MiB کلیلە هەڕەمەکییە ساختەکان بە بەردەوامی بە `@ihash.Stream::fill`
