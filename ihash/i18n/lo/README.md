# ihash

ຫໍ່ສຳລັບການຫາຮາຊ໌ໄວ, XOF ແລະ ກະແສກີລະທີ່ສາມາດກະໂດດໄປໄດ້ ທີ່ອີງໃສ່ຟັງຊັນແຕ່ລະຮອບຂອງ AES ແລະ ການຫໍ່ຫ່າຍແບບຕົ້ນໄມ້ SIMD ຫຼາຍຊັ້ນ, ພຶດຕິກຳສອດຄ່ອງກັບໂປຣໂຕຄອລ [ihash](https://github.com/u220/ihash) ຂອງ Rust, ທຸກເປົ້າໝາຍໃຫ້ຜົນລັບບິດເທົ່າກັນ.

ເປົ້າໝາຍ Native ໃຊ້ ARMv8 Crypto AES ແລະ x86_64 AVX-512 VAES / AES-NI (ແຈກຢາຍໃນເວລາເຮັດວຽກ, ຫຼຸດລົງໃຊ້ແບບສະເກລາເພື່ອຮອງຮັບໂປຣເຊັສເຊີທີ່ບໍ່ມີຄຳສັ່ງແຮດແວ), ເປົ້າໝາຍ Wasm ເປີດໃຊ້ SIMD128 VPERM AES, ສ່ວນເປົ້າໝາຍ Wasm-GC ແລະ JS ໃຊ້ T-Table AES ໂດຍບໍ່ມີການຈັດສັນ heap, ພ້ອມທັງໃຫ້ຜົນສະຫຼຸບຫຼາຍຄວາມກວ້າງ, `Hasher` ສຳລັບການຫາຮາຊ໌ແບບເພີ່ມເຕີມ ແລະ `Stream` ທີ່ເປັນຕົວອ່ານກະແສກີລະທີ່ຮອງຮັບ `seek` / `fork`.

## ຕົວຢ່າງການໃຊ້ງານ

ນຳເຂົ້າໃນ `moon.pkg`:

```moonbit
import {
  "anydb/api/ihash",
}
```

ຄຳນວນຜົນສະຫຼຸບຫຼາຍຄວາມກວ້າງ, ຂຽນແບບເພີ່ມເຕີມ ແລະ ສ້າງກະແສກີລະທີ່ແນ່ນອນ:

```moonbit
// ຄຳນວນຜົນສະຫຼຸບ 64 ບິດ ແລະ 256 ບິດໃນຄັ້ງດຽວ
let h64 = @ihash.hash64(b"hello world")
let root = @ihash.hash256(b"hello world", seed=42UL)

// ຂຽນຂໍ້ມູນແບບສະຕຣີມເພີ່ມເຕີມ ດ້ວຍຂໍ້ມູນສະເກລາ ແລະ ແຖວໄບຕ໌ຫຼາຍຊະນິດ
let hasher = @ihash.Hasher(seed=1UL)
hasher.update(b"chunk-1")
hasher.write_uint64(99UL)
let digest = hasher.finalize()

// ສ້າງກະແສກີລະທີ່ສາມາດກະໂດດໄປຍັງຕຳແໜ່ງໃດໜຶ່ງ (seek) ແລະ ແບ່ງສາຂາ (fork) ໄດ້
let stream = @ihash.Stream(b"seed-key")
let buf = FixedArray::make(64, b'\x00')
stream.fill(buf)
stream.seek(16UL)
let child = stream.fork(b"sub-stream")
let next_word = child.next_uint64()
```

## ຄຳອະທິບາຍອິນເຕີເຟດ

### ການຄຳນວນຜົນສະຫຼຸບ

- `hash32(data, seed?)` / `hash64(data, seed?)` / `hash128(data, seed?)` / `hash256(data, seed?)`: ຮັບ `BytesView` ແບບ zero-copy ແລະ ສາມາດລະບຸ `seed` ໄດ້, ເພື່ອຄຳນວນຜົນສະຫຼຸບແບບ little-endian ຄວາມກວ້າງຕ່າງໆ
- `hash64_fixedarray(buf, offset, length, seed?)` / `hash256_fixedarray(buf, offset, length, out, seed?)`: ອິນເຕີເຟດຄຳນວນຜົນສະຫຼຸບແບບ zero-copy ສຳລັບ `FixedArray[Byte]`

### ການຂຽນແບບເພີ່ມເຕີມ ແລະ ກະແສກີລະແບບສະຕຣີມ

- `Hasher`: `Hasher(seed?)`, `reset()`, `write_byte`, `write_uint16`, `write_uint32`, `write_uint64`, `write_uint128`, `update(view)`, `finalize`, `finalize_uint128`
- `Stream`: `Stream(data, seed?)`, `from_root(root)`, `root()`, `position()`, `seek(pos)`, `fork(label)`, `fill(dst, offset?, length?)`, `fill_uint64(dst, offset?, length?)`, `xor_in_place(buf, offset?, length?)`, `next_uint64()`

## ການປະເມີນປະສິດທິພາບ

${ ./bench.md }

ຊອບແວແຫຼ່ງປະເມີນ ແລະ ສະຄຣິບສ້າງແຜນພາບ ເບິ່ງໄດ້ທີ່ [ihash/bench](https://atomgit.com/anydb/api/tree/main/ihash/bench).
