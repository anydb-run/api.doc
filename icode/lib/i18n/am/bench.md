በ [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) ላይ የተመሠረቱ አራት የመረጃ ስብስቦችን（`log`፣ `mesh`፣ `minecraft_savedata`፣ `mk48`）በመጠቀም፣ በ Native（Apple M2 Max）እና በ Wasm-GC（moonrun release）ላይ፣ `icode`ን ከይፋዊው `moonbitlang/protobuf` እና ከመደበኛ ላይብረሪው `@json` ጋር አነጻጠርን፦

- ከ`moonbitlang/protobuf` ጋር ሲነጻጸር፦ በሁለቱም ዒላማዎች ላይ የሴሪያላይዜሽን ጂኦሜትሪካዊ አማካይ ትራፊክ 16.5x፣ የዲሴሪያላይዜሽን 10.8x ጨምሯል፤ የመነሻ መጠን ደግሞ 57.5% ቀንሷል
- ከ`core/json` ጋር ሲነጻጸር፦ በሁለቱም ዒላማዎች ላይ የሴሪያላይዜሽን ጂኦሜትሪካዊ አማካይ ትራፊክ 23.6x፣ የዲሴሪያላይዜሽን 28.8x ጨምሯል፤ የመነሻ መጠን ደግሞ 87.6% ቀንሷል

![የMoonBit ሴሪያላይዜሽን እና ዲሴሪያላይዜሽን ትራፊክ ንጽጽር（Native እና Wasm-GC）](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![የMoonBit ኢንኮዲንግ መጠን ንጽጽር（icode፣ moonbitlang/protobuf፣ JSON）](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native（Apple M2 Max · aarch64 · SIMD）

- ከ`moonbitlang/protobuf` ጋር ሲነጻጸር የጂኦሜትሪካዊ አማካይ ትራፊክ ጭማሪ፦ ሴሪያላይዜሽን 31.0x፣ ዲሴሪያላይዜሽን 8.9x
- ከ`core/json` ጋር ሲነጻጸር የጂኦሜትሪካዊ አማካይ ትራፊክ ጭማሪ፦ ሴሪያላይዜሽን 33.1x፣ ዲሴሪያላይዜሽን 26.7x

- `log`（10,000 የተደራጁ ሎጎች）፦ የሴሪያላይዜሽን ትራፊክ `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s፤ የዲሴሪያላይዜሽን ትራፊክ `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh`（25,000 የ3D ሦስት ማዕዘናት）፦ የሴሪያላይዜሽን ትራፊክ `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s፤ የዲሴሪያላይዜሽን ትራፊክ `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata`（500 የተወላለሉ የተጫዋች ፕሮፋይሎች）፦ የሴሪያላይዜሽን ትራፊክ `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s፤ የዲሴሪያላይዜሽን ትራፊክ `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48`（1,000 የኢንቲቲ ማዘመኖች）፦ የሴሪያላይዜሽን ትራፊክ `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s፤ የዲሴሪያላይዜሽን ትራፊክ `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC（moonrun · release）

- ከ`moonbitlang/protobuf` ጋር ሲነጻጸር የጂኦሜትሪካዊ አማካይ ትራፊክ ጭማሪ፦ ሴሪያላይዜሽን 8.8x፣ ዲሴሪያላይዜሽን 13.0x
- ከ`core/json` ጋር ሲነጻጸር የጂኦሜትሪካዊ አማካይ ትራፊክ ጭማሪ፦ ሴሪያላይዜሽን 16.8x፣ ዲሴሪያላይዜሽን 31.1x

- `log`（10,000 የተደራጁ ሎጎች）፦ የሴሪያላይዜሽን ትራፊክ `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s፤ የዲሴሪያላይዜሽን ትራፊክ `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh`（25,000 የ3D ሦስት ማዕዘናት）፦ የሴሪያላይዜሽን ትራፊክ `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s፤ የዲሴሪያላይዜሽን ትራፊክ `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata`（500 የተወላለሉ የተጫዋች ፕሮፋይሎች）፦ የሴሪያላይዜሽን ትራፊክ `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s፤ የዲሴሪያላይዜሽን ትራፊክ `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48`（1,000 የኢንቲቲ ማዘመኖች）፦ የሴሪያላይዜሽን ትራፊክ `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s፤ የዲሴሪያላይዜሽን ትራፊክ `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### የኢንኮዲንግ መጠን እና ደረጃዊ ማጠቃለያ

- `log`（10,000 የተደራጁ ሎጎች）፦ `icode` 351.4 KiB（359805 B፣ fnv64 `4656c3b0436bcfb2`）፣ `protobuf` 864.9 KiB（59.4% ቆጥቧል）፣ `json` 1.76 MiB（80.5% ቆጥቧል）።
- `mesh`（25,000 የ3D ሦስት ማዕዘኖች）፦ `icode` 1.00 MiB（1050106 B፣ fnv64 `cdc60e698f493558`）፣ `protobuf` 1.67 MiB（40.0% ቆጥቧል）፣ `json` 7.47 MiB（86.6% ቆጥቧል）።
- `minecraft_savedata`（500 የተወላለሉ የተጫዋች መገለጫዎች）፡ `icode` 168.1 KiB（172086 B፣ fnv64 `ccb4ad8c8fd59e6a`）፣ `protobuf` 599.2 KiB（ቅነስ 72.0%）፣ `json` 1.64 MiB（ቅነስ 90.0%）
- `mk48`（1 ሺህ የኤንቲቲ ማሻሻያዎች）፡ `icode` 856.1 KiB（876601 B፣ fnv64 `379d8bf345a2631c`）፣ `protobuf` 1.75 MiB（ቅነስ 52.2%）፣ `json` 9.21 MiB（ቅነስ 90.9%）
