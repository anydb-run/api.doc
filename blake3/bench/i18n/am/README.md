# blake3/bench

የBLAKE3 ክሪፕቶግራፊክ ሃሽ እና የቁርጥራጭ ንዑስ ዛፍ ማዋሃድ አፈጻጸም መለኪያ ስብስብ፤ በተለያዩ ዒላማዎች ላይ የሚደርሰውን የመተላለፍ ፍጥነት በይፋዊው የRust `blake3` እና `b3_tree` ጋር በማነጻጸር ይመዘግባል።

ዋናው ላይብረሪ በ[blake3](https://github.com/anydb-run/api/tree/main/blake3) ላይ ሲገኝ፣ አጠቃላይ የመለኪያ መሣሪያውን ደግሞ በ[bench](https://github.com/anydb-run/api/tree/main/bench) ላይ ይገኛል።

## የማስኬድ ዘዴ

በNative ወይም Wasm-GC ሥር የrelease መለኪያውን አስኬዱ (የJSON መለኪያዎችን ያወጣል)፦

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

የRust የንጽጽር ቡድንን እና የMoonBitን በተለያዩ ዒላማዎች ላይ የሚደረግ አጠቃላይ ግምገማ አስኬዱ፦

```bash
bun ./blake3/bench/script/run.js
```

በአካል ይቅርቅሩ ወይም የንጽጽር SVG ሥዕላዊ መግለጫዎችን ይፈጥሩ፤ እንዲሁም የሙቀት ነጥብ ናሙና ማውጣትን እና የWAT ትንተናን አስኬዱ፦

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## የግምገማ ፕሮጀክቶች

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`፦ በተለያዩ የእቀዳ መጠኖች ላይ የ`@blake3.hash` አንድ ጊዜ የሃሽ ማጠቃለያ መተላለፍ ፍጥነት
- `hash_blocks_4m`፦ `@blake3.hash_blocks` በትልቅ የጭነት ቁርጥራጮች ላይ ሁሉንም ንዑስ ቁርጥራጭ ሃሾች ለማውጣት የሚወስደው ጊዜ
- `merge_root`፦ `@blake3.merge_root` ለንዑስ ቁርጥራጭ ማጠቃለያዎች ሰንጠረዥ Merkle ዛፍ ማዋሃድ ሲያከናውን የሚወስደው ጊዜ
