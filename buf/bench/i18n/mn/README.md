# buf/bench

Өндөр гүйцэтгэлтэй байтын буфер болон тэг хуулалтгүй сканлалтын үндсэн хэмжилтийн багц бөгөөд [buf](https://github.com/anydb-run/api/tree/main/buf)（`ByteBuf` болон `ReadBuf`）-ийг стандарт сангийн `@buffer.Buffer`, `BytesView` болон скаляр задаргааны хэрэгжүүлэлттэй харьцуулна.

## Ажиллуулах арга

Native эсвэл Wasm-GC орчинд release үндсэн хэмжилтийг ажиллуулах:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Үндсэн хэмжилтийн скриптээр ажиллуулж, харьцуулалтын диаграмм эсвэл халуун цэгийн шинжилгээг гаргах:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Үнэлгээний зүйлс

- `push_u32_le_4k` / `push_u64_le_4k`: Багцаар бага эрэмбэтэй 32 болон 64 битийн тэмдэггүй бүхэл тоог бичих
- `push_bytes_64k` / `push_utf8_4k`: Том хэмжээтэй байтын хэсгийг нэмж, ASCII/UTF-8 мөрнийг кодчилж бичих
- `frame_mux_4k`: Урт буцаан бөглөх（`patch_uint32_le`）орж, олон фреймийн хоёртын багцыг дахин ашиглаж бичих
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf`-ээр нэг байт（`\n`）болон мөр солих тэмдэгт（`\r\n`）-ийг хурдан сканлалт
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64`-аар ASCII арван настай бүхэл тоог багцаар задлах
