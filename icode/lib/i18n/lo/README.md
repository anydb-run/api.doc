# icode/lib

MoonBit ຊຸດໂປຣແກຣມຫຼັກສຳລັບການເຊີນລະຫັດ ແລະ ແຍກລະຫັດຂໍ້ມູນບິດສອງຖານແບບຄ້ຳ, ເປີ້ນໃຫ້ເປົ້າໝາຍສອງຢ່າງຄື Native (LLVM) ແລະ Wasm-GC.

ຟີລ໌ປະເພດດຽວກັນຈະຖືກຈັດໝູ່ ແລະ ບີບອັດຕາມຄ້ຳ, ດູແລທັງຂະໜາດນ້ອຍ ແລະ ປະສິດທິພາບສູງ, ແລະ ຮັກສາຄວາມສອດຄ່ອງກັບໂປຣໂຕຄອລໄວ໌ little-endian ຂອງ `icode` ເວີຊັນ Rust.

## ການວັດແທກປະສິດທິພາບ

${ ./bench.md }

## ຕົວຢ່າງການຕິດຕັ້ງ ແລະ ການໃຊ້ງານ

ຕິດຕັ້ງ dependencies ແລະ ເຄື່ອງມືສ້າງໂຄດ:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

ນຳເຂົ້າ runtime ໃນ `moon.pkg` (`#icode.*` ເປັນ namespace ຂອງ attribute ສະເພາະ external tool ຂອງ MoonBit, ບໍ່ເກີດ compiler warning):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

ເພີ່ມ attribute `#icode._` ໃສ່ struct ຫຼື enum, ແລ້ວ run `icode-gen` ເພື່ອສ້າງໂຄດ encode/decode `*.icode.mbt` ຈາກນັ້ນກໍສາມາດ call ໄດ້ໂດຍກົງ:

```moonbit
// ເຊີນລະຫັດ ແລະ ແຍກລະຫັດໂດຍກົງ
let raw = @icode.encode(value)
let restored : MyType = @icode.decode(raw)

// ນຳໃຊ້ buffer ອອກຜົນຊ້ຳ ເພື່ອຫຼຸດການຈັດສັນຄວາມຈຳ
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// ກຳນົດຂອບເຂດຄວາມຍາວສູງສຸດການແຍກລະຫັດດ້ວຍຕົນເອງ (ປ້ອງກັນຂໍ້ມູນເຂົ້າທີ່ຜິດຮູບແບບ ແລະ ມີຈໍາພາບ)
let checked : MyType = @icode.decode_with_limit(bytes, 1048576)
```

## ໜ້າຕ່າງຫຼັກ

- `encode`: ເຊີນລະຫັດຄ່າທີ່ປະຕິບັດຕາມ `Encode` ໃຫ້ເປັນສະຕຣີມໄບທ່າງ little-endian ທີ່ກຳນົດແນ່ນອນ
- `encode_with_out`: ນຳໃຊ້ buffer `Out` ຊ້ຳ ເພື່ອເຊີນລະຫັດ
- `decode`: ແຍກລະຫັດຄ່າທີ່ປະຕິບັດຕາມ `Decode` ໂດຍໃຊ້ຂອບເຂດສູງສຸດທີ່ກຳນົດໄວ້, ຖ້າລົ້ມເຫຼວຈະ throw `IcodeError`
- `decode_with_limit`: ແຍກລະຫັດໂດຍໃຊ້ຂອບເຂດຄວາມຍາວຄ້ຳທີ່ກຳນົດເອງ
- `Out::new` / `Out::clear`: ສ້າງ ແລະ ລວບລວມ buffer ເຊີນລະຫັດທີ່ນຳໃຊ້ຊ້ຳໄດ້
- `IcodeError`: ເອນູເມີຂໍ້ຜິດພາດການແຍກລະຫັດ (ລວມມີ ເກີນຂອບເຂດ, ເຊີນລະຫັດຜິດຮູບ, ກວດສອບ UTF-8 ລົ້ມເຫຼວ, ແປ້ນຊ້ຳ ແລະ ອື່ນໆ)
