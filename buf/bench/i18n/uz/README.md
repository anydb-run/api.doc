# buf/bench

Yuqori unumdor bayt buferlari va nol nusxalashli skanerlash bo'yicha benchmark to'plami. [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` va `ReadBuf`) standart kutubxonadagi `@buffer.Buffer`, `BytesView` hamda skalyar tahlil implementatsiyalari bilan taqqoslanadi.

## Ishga tushirish tartibi

Native yoki Wasm-GC muhitida release benchmarkini ishga tushiring:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Benchmark skripti orqali ishga tushirib, taqqoslash diagrammasi yoki eng ko'p vaqt sarflaydigan qismlar tahlilini chiqaring:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Baholash turlari

- `push_u32_le_4k` / `push_u64_le_4k`: little-endian tartibdagi 32-bit va 64-bit ishorasiz butun sonlarni to'plam holatida yozish
- `push_bytes_64k` / `push_utf8_4k`: katta hajmdagi bayt kesimlarini qo'shish hamda ASCII/UTF-8 satrlarini kodlab yozish
- `frame_mux_4k`: uzunlikni keyinchalik to'ldirish (`patch_uint32_le`) bilan bir nechta ramkali ikkilik paketlarni multiplekslash orqali yozish
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf` orqali bitta bayt (`\n`) va qator almashinish belgisini (`\r\n`) yuqori tezlikda skanerlash
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` yordamida ASCII o'nlik butun sonlarini to'plam holatida tahlil qilish
