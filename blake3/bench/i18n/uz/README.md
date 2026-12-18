# blake3/bench

BLAKE3 kriptografik xeshlash va bloklar asosidagi subtreeslarni birlashtirish unumdorligi benchmark to'plami; turli maqsadlar bo'ylab o'tkazish qobiliyatini o'lchab, rasmiy Rust `blake3` hamda `b3_tree` bilan taqqoslab baholaydi.

Asosiy kutubxona [blake3](https://github.com/anydb-run/api/tree/main/blake3) da, universal benchmark vositasi esa [bench](https://github.com/anydb-run/api/tree/main/bench) da joylashgan.

## Ishga tushirish usuli

Native yoki Wasm-GC muhitida release benchmark'ni ishga tushiring (JSON ko'rsatkichlari chiqariladi):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust nazorat guruhi va MoonBit'ning turli maqsadlar bo'ylab umumiy baholashini ishga tushiring:

```bash
bun ./blake3/bench/script/run.js
```

Mahalliy oldindan ko'rish yoki taqqoslovchi SVG diagrammasini yaratish, shuningdek, faol joylarni namunalash va WAT tahlilini ishga tushirish:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Baholash ko'rsatkichlari

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: turli kirish hajmlarida `@blake3.hash` ning bir martalik xulosa o'tkazish qobiliyati
- `hash_blocks_4m`: `@blake3.hash_blocks` ning katta hajmdagi yuklama bo'yicha barcha qismiy bloklar xeshlarini chiqarishga sarflaydigan vaqti
- `merge_root`: `@blake3.merge_root` ning qismiy bloklar xulosalari massiviga Merkle daraxti asosida birlashtirishni bajarishga sarflaydigan vaqti
