# blake3/bench

BLAKE3 криптографийн хэш болон блокуудын дэд модны нэгтгэлтийн гүйцэтгэлийн стандарт тестийн багц, өөр өөр байгуулдам дээрх дамжуулалтын хэмжээг хэмжиж албан ёсны Rust `blake3` болон `b3_tree`-тэй харьцуулж үнэлдэг.

Үндсэн сан нь [blake3](https://github.com/anydb-run/api/tree/main/blake3) дээр байрладаг, нийтлэг стандарт тестийн хэрэгслийг [bench](https://github.com/anydb-run/api/tree/main/bench) дээрээс харна уу.

## Ажиллуулах арга

Native эсвэл Wasm-GC орчинд release стандарт тестийг ажиллуулна (JSON хэлбэрийн үзүүлэлт гаргана):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust-ын харьцуулалтын багц болон MoonBit-ийн өөр өөр байгуулдам дахь нэгдсэн үнэлгээг ажиллуулна:

```bash
bun ./blake3/bench/script/run.js
```

Орон нутагт урьдчилан харах эсвэл харьцуулалтын SVG диаграмм үүсгэх, мөн идэвхтэй хэсгүүдийн түүвэрлэлт болон WAT шинжилгээг ажиллуулна:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Үнэлгээний төрлүүд

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: өөр өөр хэмжээтэй оролтын хувьд `@blake3.hash`-ын нэг удаагийн хэшийн дамжуулалтын хэмжээ
- `hash_blocks_4m`: `@blake3.hash_blocks` том ачаалал дээр бүх дэд блокийн хэшийг гаргахад зарцуулах хугацаа
- `merge_root`: `@blake3.merge_root` дэд блокийн хэшийн массивыг Мерклийн модоор нэгтгэхэд зарцуулах хугацаа
