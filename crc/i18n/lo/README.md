# crc

ຫ້ອງປະກອບການກວດກາຄວາມຊ້ຳຊ້ອນ (CRC) ທີ່ພັດທະນາດ້ວຍ MoonBit ລ້ວນໆ, ຮອງຮັບເປົ້າໝາຍ Native, Wasm-GC, Wasm ແລະ JS.

ມີ CRC16-XMODEM, CRC16-CCITT-FALSE ສຳຮອງໃນຕົວ, ພ້ອມທັງ CRC32 ແລະ CRC32C ທີ່ປັບປຸງປະສິດທິພາບດ້ວຍຕາຕະລາງຄົ້ນຫາແບບຄູ່ຂະໜານ, ພ້ອມສະໜອງເຄື່ອງຄຳນວນແບບສະໄຕຣມເພີ່ມເຕີມ ແລະ ສ່ວນຕໍ່ລາຍການລວມເມທຣິກ GF(2).

## ຕົວຢ່າງການໃຊ້ງານ

ນຳເຂົ້າໃນ `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

ຄຳນວນເທື່ອດຽວ ຫຼື ຄຳນວນແບບເພີ່ມເຕີມເທື່ອລະສ່ວນ ແລ້ວລວມຜົນກວດກາ:

```moonbit
// ຄຳນວນ CRC16-XMODEM, CRC32 ແລະ CRC32C ເທື່ອດຽວ
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// ຄຳນວນແບບເພີ່ມເຕີມເທື່ອລະສ່ວນແລ້ວຣີເຊັດເພື່ອນຳໃຊ້ຄືນ
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// ສາມາດລວມຜົນກວດກາຂອງຂໍ້ມູນສອງສ່ວນໄດ້ໂດຍບໍ່ຈຳເປັນຕ້ອງມີຂໍ້ມູນຕົ້ນສະບັບ
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## ຂັ້ນຕອນວິທີ ແລະ ຄຸນສົມບັດ

- ທຸກສ່ວນຕໍ່ລາຍການຮັບ `BytesView`, ການອ່ານແບບແບ່ງສ່ວນບໍ່ຈຳເປັນຕ້ອງກັອບປີ້
- CRC32 ແລະ CRC32C ໃຊ້ວົງຮອບຫຼັກທີ່ຄົ້ນຫາຕາຕະລາງແບບແບ່ງສ່ວນ, ໃນແຕ່ລະການເຮັດຊ້ຳຈະປະມວນຜົນຫຼາຍໄບໂຕພ້ອມກັນເພື່ອເພີ່ມປະສິດທິພາບຂອງຂໍ້ມູນຂະໜາດໃຫຍ່
- `crc32_combine` ແລະ `crc32c_combine` ໃຊ້ກຳລັງໄວຂອງເມທຣິກ GF(2), ລວມຜົນກວດກາແບບແບ່ງສ່ວນໄດ້ໃນເວລາລະດັບລໍກາຣິທຶມ

## ຄຳອະທິບາຍສ່ວນຕໍ່ລາຍການ

### ການກວດກາແບບສິບຫົກບິດ

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: ຄຳນວນ CRC16-XMODEM ຂອງອາເລ ໄບໂຕ ຫຼື ຂໍ້ຄວາມ ASCII ລ້ວນໆເທື່ອດຽວ (ຄ່າເລີ່ມຕົ້ນແມ່ນສູນທັງໝົດ, ເໝາະສົມສຳລັບການຮາຊ໌ຊ່ອງສະເໝີກຸ່ມ)
- `crc16_ccitt(data)`: ຄຳນວນ CRC16-CCITT-FALSE ເທື່ອດຽວ
- `Crc16::xmodem()` / `Crc16::ccitt()`: ສ້າງເຄື່ອງຄຳນວນແບບເພີ່ມເຕີມ, ໃຊ້ງານຮ່ວມກັບ `update(chunk)`, `finalize()` ແລະ `reset()`

### ການກວດກາແບບສາມສິບສອງບິດ

- `crc32(data)` / `crc32c(data)`: ຄຳນວນຜົນກວດກາ IEEE 802.3 ແລະ Castagnoli ເທື່ອດຽວ
- `Crc32::ieee()` / `Crc32::castagnoli()`: ສ້າງເຄື່ອງຄຳນວນແບບເພີ່ມເຕີມ, ໃຊ້ງານຮ່ວມກັບ `update(chunk)`, `finalize()` ແລະ `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: ລວມຜົນກວດກາຂອງສອງສ່ວນທີ່ຢູ່ຕິດກັນໃຫ້ເປັນຜົນກວດກາຂອງຂໍ້ມູນທີ່ຕໍ່ກັນ

ເບິ່ງຊໍໂຣດໂຄດ ແລະ ການທົດສອບໄດ້ທີ່ [crc](https://github.com/anydb-run/api/tree/main/crc).
