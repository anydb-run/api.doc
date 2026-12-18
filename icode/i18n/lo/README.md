# anydb/icode

ຫ້ອງປະກອບການສີຽນຊາລ໌ ແລະ ຍົກເລີກການສີຽນຊາລ໌ແບບເບດຕາມແນວຕັ້ງຂອງ MoonBit ສຳລັບເປົ້າໝາຍສອງທາງ Native (LLVM) ແລະ Wasm-GC, ສາມາດເຊື່ອມຕໍ່ກັນໄດ້ທຸກໄບຕ໌ກັບ `icode` ເວີຊັນ Rust ແລະ `@i18n.site/icode` ເວີຊັນ JS ໂດຍໃຊ້ໂປຣໂຕຄອລລຳດັບ little-endian.

ສະໜາມປະເພດດຽວກັນຖືກຈັດໝູ່ຄືນໃໝ່ຕາມແນວຕັ້ງ, ປະສົມປະສານກັບການບີບອັດບິດ, ການແກ້ໄຂຄວາມຜິດປົກກະຕິແບບ PFOR, ຄຳສັບສະເພາະສ່ວນຂອງສາຍຕົວອັກສອນ ແລະ v128 SIMD / ແຜ່ນສັນຍານສະເກລາ, ເພື່ອສົມດຸນທັງຜົນຜະລິດສູງ ແລະ ຂະໜາດການເຂົ້າລະຫັດຕ່ຳ.

## ການຕິດຕັ້ງ ແລະ ການກຳນົດຄ່າ

ເພີ່ມຄວາມຕ້ອງການໃນເວລາເຮັດວຽກໃນໂຄງການ ແລະ ຕິດຕັ້ງເຄື່ອງມືສັບພາວະສຳລັບການສ້າງໂຄດ:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

ໃນໄດເຣັກທໍຣີຂອງແພັກເກດທີ່ຕ້ອງການການເຊີງລະຫັດ ແລະ ດີເຊີງລະຫັດ ໃຫ້ກຳນົດຄ່າ `moon.pkg` (ໃຊ້ປະລິພູມຊື່ສົມບັດເຄື່ອງມືພາຍນອກຂອງ MoonBit `#icode.*` ຄອມພິວເຕີບໍ່ສະແດງຄຳເຕືອນເລີຍ ແລະ ບໍ່ຈຳເປັນຕ້ອງປິດການແຈ້ງເຕືອນໃດໆ):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## ການເລີ່ມຕົ້ນໄວ

ໃສ່ແນວາມ `#icode._` ເທິງໂຄງສ້າງ ຫຼື ເອນູເມີ (ຫຼື ໃສ່ແນວາມ `#icode.encode` / `#icode.decode` ແຍກຕ່າງຫາກ):

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

ເຮັດວຽກ `icode-gen` ເພື່ອສ້າງໂຄດເຂົ້າ-ອອກລະຫັດ `*.icode.mbt` ໃນໄດເຣັກທໍຣີດຽວກັນ (ໃນໂໝດກວດສອບ CI ໃຊ້ `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

ສີຽນຊາລ໌ ຫຼື ຍົກເລີກການສີຽນຊາລ໌ໂດຍກົງໃນໂຄດທຸລະກິດ:

```moonbit
// ເຂົ້າລະຫັດ ແລະ ອອກລະຫັດໂດຍກົງ
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// ໃຊ້ບັບເຟີຜົນລັບຄືນໃໝ່ເພື່ອຫຼຸດການຈັດສັນໜ່ວຍຄວາມຈຳ
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// ກຳນົດຂອບເຂດຄວາມຍາວສູງສຸດຂອງການອອກລະຫັດ (ເພື່ອປ້ອງກັນຂໍ້ມູນທີ່ຖືກສ້າງຂຶ້ນຢ່າງຮ້າຍໄຮ)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## ສ່ວນປະກອບຂອງໂມດູນ

- `anydb/icode/lib`: ໂຕເຮັດວຽກເບດຕາມແນວຕັ້ງຫຼັກ (`Encode`, `Decode`, `Out`, `IcodeError`, ຕົວອອກລະຫັດການບີບອັດແບບ SIMD ແລະ ສະເກລາ)
- `anydb/icode/ast`: ຫໍປຶກສາສຳລັບການວິເຄາະໄວຍາກອນ `#icode.*` ແລະ ການສ້າງລະຫັດ ໂດຍອີງໃສ່ `moonbitlang/parser`
- `anydb/icode/icode-gen`: ເຄື່ອງມືສ້າງໂຄດທີ່ເຮັດວຽກໂດຍເອກະລາດ `icode-gen`, ສະແກນໂຄດແຫຼ່ງທີ່ມາ ແລະ ສ້າງ `*.icode.mbt`

## ການປະເມີນປະສິດທິພາບ

ໂດຍອີງໃສ່ສີ່ຊຸດມາດຕະຖານ `log`, `mesh`, `minecraft_savedata` ແລະ `mk48`, ທຽບທຽບກັບ `moonbitlang/protobuf` ແລະ `@json` ເວີຊັນທາງການໃນ Native (Apple M2 Max) ແລະ Wasm-GC (moonrun release):

- ເມື່ອທຽບກັບ `moonbitlang/protobuf`: ປະສິດທິພາບການສະກົດເຊີງສອງເປົ້າໝາຍໃນຮູບຄ່າສະເລ່ຍເລຂາຄະຕິເພີ່ມຂຶ້ນ 16.5x (Native 31.0x, Wasm-GC 8.8x) ການດີເຊີງເພີ່ມຂຶ້ນ 10.8x (Native 8.9x, Wasm-GC 13.0x) ແລະ ຂະໜາດດັ້ງເດີມຫຼຸດລົງ 57.5%
- ເມື່ອທຽບກັບ `core/json`: ປະສິດທິພາບການສະກົດເຊີງສອງເປົ້າໝາຍໃນຮູບຄ່າສະເລ່ຍເລຂາຄະຕິເພີ່ມຂຶ້ນ 23.6x (Native 33.1x, Wasm-GC 16.8x) ການດີເຊີງເພີ່ມຂຶ້ນ 28.8x (Native 26.7x, Wasm-GC 31.1x) ແລະ ຂະໜາດດັ້ງເດີມຫຼຸດລົງ 87.6%

![ການທຽບປະສິດທິພາບການສະກົດເຊີງ ແລະ ດີເຊີງຂອງ MoonBit (Native ແລະ Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![ການທຽບທຽບຂະໜາດການເຂົ້າລະຫັດຂອງ MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
