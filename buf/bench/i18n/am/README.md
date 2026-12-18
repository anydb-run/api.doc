# buf/bench

የከፍተኛ አፈጻጸም ባይት ቡፈርና ዜሮ-ኮፒ ማጥራት መደበኛ ሙከራ ስብስብ፤ [buf](https://github.com/anydb-run/api/tree/main/buf)ን (`ByteBuf` እና `ReadBuf`) ከመደበኛ ላይብረሪ `@buffer.Buffer`፣ `BytesView` እና ከስካላር ትንተና አሰራርቶች ጋር ያነጻጸረ ሲሆን።

## የሥራ ዘዴ

በ Native ወይም Wasm-GC ሥር የ release መደበኛ ሙከራን አስኬዱ፦

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

በመደበኛ ሙከራ ስክሪፕት አማካይነት አስኬደው የማነጻጸሪያ ግራፎችን ወይም የማጣሪያ ውጤቶችን አውጡ፦

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## የግምገማ ፕሮጀክቶች

- `push_u32_le_4k` / `push_u64_le_4k`፦ የሌተር-ንድፍ 32-ቢት እና 64-ቢት ያልተገደቡ ኢንቲጀሮችን በጥብብ መጻፍ
- `push_bytes_64k` / `push_utf8_4k`፦ ትልቅ የባይት ቁራጭ መጨመር እና ASCII/UTF-8 ግሮፎችን በኮድ ማስገባት
- `frame_mux_4k`፦ ርዝመትን በኋላ ለመሙላት (`patch_uint32_le`) የሚያስችል ብዙ-ፍሬም የባይነሪ ፓኬጅ ማቀናበሪያ መጻፍ
- `find_byte_4k` / `find_crlf_4k`፦ በ `ReadBuf` ውስጥ የአንድ ባይት (`\n`) እና የመስመር መለያ (`\r\n`) ፈጣን ማጥራት
- `parse_i64_64x18`፦ `ReadBuf::parse_ascii_int64` በጥብብ ASCII ዲሲማል ኢንቲጀሮችን መተንተን
