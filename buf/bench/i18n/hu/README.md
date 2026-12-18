# buf/bench

Magas teljesítményű bájtpuffer- és nullamásolásos szkennelési benchmark-csomag, amely a [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` és `ReadBuf`) könyvtárat hasonlítja össze a standard könyvtár `@buffer.Buffer`, `BytesView` és skaláris feldolgozási megvalósításaival.

## Működtetés

Release benchmark futtatása Native vagy Wasm-GC környezetben:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

A benchmark szkripttel történő futtatás, majd az összehasonlító diagramok vagy a forró pontok elemzésének kimenete:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Értékelendő műveletek

- `push_u32_le_4k` / `push_u64_le_4k`: kisendiánus 32 bites és 64 bites előjel nélküli egész számok tömeges írása
- `push_bytes_64k` / `push_utf8_4k`: nagy bájtszeletek hozzáadása, valamint ASCII/UTF-8 karakterláncok kódolt írása
- `frame_mux_4k`: többkeretes bináris csomagok multiplexelt írása hosszúság utólagos kitöltésével (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: gyors szkennelés a `ReadBuf` segítségével egyetlen bájtra (`\n`), illetve sortörésre (`\r\n`)
- `parse_i64_64x18`: a `ReadBuf::parse_ascii_int64` segítségével ASCII decimális egész számok tömeges feldolgozása
