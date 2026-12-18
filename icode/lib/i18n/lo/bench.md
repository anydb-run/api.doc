ອີງໃສ່ຊຸດຂໍ້ມູນ 4 ຊຸດຈາກ [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), ທີ່ Native (Apple M2 Max) ແລະ Wasm-GC (moonrun release), ໄດ້ປຽບທຽບ `icode` ກັບ `moonbitlang/protobuf` ຂອງ MoonBit ແລະ `@json` ຂອງຫ້ອງສະໝຸດມາດຕະຖານ:

- ເມື່ອທຽບກັບ `moonbitlang/protobuf`：ປະສິດທິພາບການສະກົດສອງທິດທາງໃນຮູບຄ່າສະເລ່ຍເລຂາຄະນິດເພີ່ມຂຶ້ນ 16.5x，ການສະກົດອອກເພີ່ມຂຶ້ນ 10.8x，ຂະໜາດໄຟລ໌ດັ້ງເດີມຫຼຸດລົງ 57.5%
- ເມື່ອທຽບກັບ `core/json`：ປະສິດທິພາບການສະກົດສອງທິດທາງໃນຮູບຄ່າສະເລ່ຍເລຂາຄະນິດເພີ່ມຂຶ້ນ 23.6x，ການສະກົດອອກເພີ່ມຂຶ້ນ 28.8x，ຂະໜາດໄຟລ໌ດັ້ງເດີມຫຼຸດລົງ 87.6%

![ປຽບທຽບປະສິດທິພາບການສະກົດແລະສະກົດອອກຂອງ MoonBit (Native ແລະ Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![ການປຽບທຽບຂະໜາດຂໍ້ມູນທີ່ເຂົ້າລະຫັດຂອງ MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- ເມື່ອທຽບກັບ `moonbitlang/protobuf` ປະສິດທິພາບໃນຮູບຄ່າສະເລ່ຍເລຂາຄະນິດເພີ່ມຂຶ້ນ：ການສະກົດ 31.0x，ການສະກົດອອກ 8.9x
- ເມື່ອທຽບກັບ `core/json` ປະສິດທິພາບໃນຮູບຄ່າສະເລ່ຍເລຂາຄະນິດເພີ່ມຂຶ້ນ：ການສະກົດ 33.1x，ການສະກົດອອກ 26.7x

- `log`（ບັນທຶກໂຄງສ້າງ 1 ໝື່ນຂໍ້）：ປະສິດທິພາບການສະກົດ `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s；ປະສິດທິພາບການສະກົດອອກ `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh`（ສາມຫຼ່ຽມ 3D 2.5 ໝື່ນອັນ）：ປະສິດທິພາບການສະກົດ `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s；ປະສິດທິພາບການສະກົດອອກ `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata`（ໄຟລ໌ຂໍ້ມູນຜູ້ຫຼິ້ນແບບຊ້ອນກັນ 500 ໄຟລ໌）：ປະສິດທິພາບການສະກົດ `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s；ປະສິດທິພາບການສະກົດອອກ `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48`（ການອັບເດດເອນທິຕີ 1 ພັນຂໍ້）：ປະສິດທິພາບການສະກົດ `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s；ປະສິດທິພາບການສະກົດອອກ `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- ເມື່ອທຽບກັບ `moonbitlang/protobuf` ປະສິດທິພາບໃນຮູບຄ່າສະເລ່ຍເລຂາຄະນິດເພີ່ມຂຶ້ນ：ການສະກົດ 8.8x，ການສະກົດອອກ 13.0x
- ເມື່ອທຽບກັບ `core/json` ປະສິດທິພາບໃນຮູບຄ່າສະເລ່ຍເລຂາຄະນິດເພີ່ມຂຶ້ນ：ການສະກົດ 16.8x，ການສະກົດອອກ 31.1x

- `log`（ບັນທຶກໂຄງສ້າງ 1 ໝື່ນຂໍ້）：ປະສິດທິພາບການສະກົດ `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s；ປະສິດທິພາບການສະກົດອອກ `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh`（ສາມຫຼ່ຽມ 3D 2.5 ໝື່ນອັນ）：ປະສິດທິພາບການສະກົດ `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s；ປະສິດທິພາບການສະກົດອອກ `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata`（ໄຟລ໌ຂໍ້ມູນຜູ້ຫຼິ້ນແບບຊ້ອນກັນ 500 ໄຟລ໌）：ປະສິດທິພາບການສະກົດ `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s；ປະສິດທິພາບການສະກົດອອກ `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48`（ການອັບເດດເອນທິຕີ 1 ພັນຂໍ້）：ປະສິດທິພາບການສະກົດ `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s；ປະສິດທິພາບການສະກົດອອກ `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### ຂະໜາດຂໍ້ມູນທີ່ເຂົ້າລະຫັດ ແລະ checksum ທີ່ແນ່ນອນ

- `log` (ບັນທຶກໂຄງສ້າງ 10,000 ລາຍການ): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (ປະຢັດ 59.4%), `json` 1.76 MiB (ປະຢັດ 80.5%)
- `mesh` (ຮູບສາມຫຼ່ຽມ 3D 25,000 ຮູບ): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (ປະຢັດ 40.0%), `json` 7.47 MiB (ປະຢັດ 86.6%)
- `minecraft_savedata`（500 ແບບຈົດໝາຍຜູ້ຫຼິ້ນແບບຊັ້ນໃນ）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（ປະຢັດ 72.0%），`json` 1.64 MiB（ປະຢັດ 90.0%）
- `mk48`（1,000 ການອັບເດດໂອບເຈັກ）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（ປະຢັດ 52.2%），`json` 9.21 MiB（ປະຢັດ 90.9%）
