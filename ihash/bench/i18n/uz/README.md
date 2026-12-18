# ihash/bench

Kriptografik bo‘lmagan yuqori tezlikdagi xeshlash va kalit oqimini yaratish bo‘yicha mezon to‘plami; [ihash](https://github.com/anydb-run/api/tree/main/ihash) ni MoonBit standart kutubxonasidagi `Hasher` hamda Rust’ning referans implementatsiyasi bilan unumdorlik jihatidan taqqoslaydi.

## Ishga tushirish usuli

Native yoki Wasm-GC muhitida release mezon testini ishga tushiring:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rust nazorat guruhi va MoonBit’ning turli maqsad platformalari bo‘ylab umumiy baholashini ishga tushiring:

```bash
bun ./ihash/bench/script/run.js
```

Taqqoslovchi SVG diagrammasini oldindan ko‘ring yoki yarating, shuningdek, unumdorlik profillashini ishga tushiring:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Baholash ko‘rsatkichlari

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: turli kirish bayt uzunliklarida `@ihash.hash64` va standart kutubxonadagi `Hasher` xulosa unumdorligini taqqoslash
- `stream_1m`: `@ihash.Stream::fill` orqali uzluksiz 1 MiB soxta tasodifiy kalit oqimini yaratish unumdorligi
