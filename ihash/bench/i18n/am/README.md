# ihash/bench

ከክሪፕቶግራፊ ውጭ ያለው ከፍተኛ ፍጥነት ያለው የሃሽ እና የቁልፍ ፍሰት ማመንጫ መደበኛ ሙከራ ስብስብ፣ [ihash](https://github.com/anydb-run/api/tree/main/ihash)ን ከ MoonBit መደበኛ ላይብረሪ `Hasher` እና ከ Rust የማጣቀሻ አተገባበር ጋር በምርት አቅም ረገድ ያነጻጽራል።

## የማስኬድ ዘዴ

በ Native ወይም Wasm-GC ሥር የ release መደበኛ ሙከራን አስኬዱ፦

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

የ Rust የንጽጽር ቡድንን እና የ MoonBitን በተለያዩ ዒላማዎች ላይ የተካሄደ ሁሉንም ያጠቃለለ ግምገማ አስኬዱ፦

```bash
bun ./ihash/bench/script/run.js
```

የንጽጽር SVG ሥዕላዊ መግለጫዎችን ይመልከቱ ወይም ይፈጥሩ፣ እንዲሁም የአፈጻጸም ትንተና አካሂዱ፦

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## የግምገማ ፕሮጀክቶች

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`፦ በተለያዩ የእታወቅ ባይቶች ርዝመቶች ሥር የ `@ihash.hash64` እና የመደበኛ ላይብረሪው `Hasher` የሃሽ ማጠቃለያ ምርት አቅም ንጽጽር
- `stream_1m`፦ `@ihash.Stream::fill` በተከታታይ 1 MiB የግራ መጋባት ቁልፍ ፍሰትን በመፍጠር የሚያሳየው ምርት አቅም
