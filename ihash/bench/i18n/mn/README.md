# ihash/bench

Криптограф бус өндөр хурдны хэш болон түлхүүрийн урсгал үүсгэх үндсэн тестийн багц бөгөөд [ihash](https://github.com/anydb-run/api/tree/main/ihash)-ыг MoonBit стандарт сангийн `Hasher` болон Rust лавлагаа хэрэгжүүлэлттэй харьцуулж гүйцэтгэлийн хэмжээг тодорхойлно.

## Ажиллуулах арга

Native эсвэл Wasm-GC орчинд release үндсэн тестийг ажиллуулах:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rust харьцуулалтын бүлэг болон MoonBit олон зорилтын нэгдсэн үнэлгээг ажиллуулах:

```bash
bun ./ihash/bench/script/run.js
```

Харьцуулалтын SVG диаграммыг урьдчилан харах эсвэл үүсгэх, мөн гүйцэтгэлийн шинжилгээг ажиллуулах:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Үнэлгээний төрлүүд

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: оролтын байтын өөр өөр уртад `@ihash.hash64` болон стандарт сангийн `Hasher`-ийн хураангуй гүйцэтгэлийн харьцуулалт
- `stream_1m`: `@ihash.Stream::fill` ашиглан тасралтгүй 1 MiB санамсаргүй түлхүүрийн урсгал үүсгэх гүйцэтгэл
